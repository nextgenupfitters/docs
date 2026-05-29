# Chapter 05 — System Architecture

> This chapter is the whole-system map: the Next.js frontend, the vanilla-PHP REST backend, the
> MySQL database, and the external services (Odoo CRM, AWS S3, Google OAuth) — how they connect,
> authenticate, and exchange data. Read it before any other Part B chapter; the rest of the
> technical reference assumes this picture.

**Audience:** Engineers joining the platform — anyone who needs the end-to-end mental model before drilling into a subsystem.
**Prerequisites:** [Chapter 00 — Executive Overview](00-chapter-executive-overview.md) for business context. No code prerequisites.
**In this chapter:**
- The two repositories and their tech stacks/versions
- System topology and the external integrations
- The API contract: base URL, JWT attachment, `?task=` routing, the JSON envelope
- Route protection at the edge (`ng_auth` cookie)
- The request lifecycle, end to end
- Where the 3D builder's catalog falls back to mock data

---

## 1. Two repositories, one product

The platform is split across **two independent repositories** that talk only over HTTP. There
is no shared code, no monorepo, and no build-time coupling — the frontend treats the backend as
a remote API and vice versa.

| Repo | Framework / runtime | Key dependencies | Versions | Entry point |
|------|--------------------|------------------|----------|-------------|
| **Frontend** (`/`) | Next.js (App Router), React, TypeScript | `next`, `react`/`react-dom`, `three`, `lucide-react`, `tailwindcss` | Next.js `16.0.10`, React `19.2.1`, Three.js `^0.182.0`, Tailwind `^4.2.1`, TypeScript `^5` | `package.json:1` |
| **Backend** (`builder-backend/`) | Vanilla PHP (no framework), MySQL via PDO | `firebase/php-jwt`, `vlucas/phpdotenv`, `aws/aws-sdk-php`, `ext-pdo` | php-jwt `^6.11`, phpdotenv `^5.6`, aws-sdk-php `3.368.0.0` | `builder-backend/init.php:1` |

The frontend dependency set is deliberately small (`package.json:11`): the heavy lifting is the
3D builder (Three.js) and the UI (React + Tailwind); everything else is the Next.js platform.
The backend pulls in only three real libraries (`builder-backend/composer.json:14`) — JWT
signing, `.env` loading, and the AWS SDK — and otherwise relies on raw PHP and PDO.

> **Note:** There is **no PHP framework** (no Laravel/Symfony) and **no ORM**. Routing is done
> by individual endpoint scripts and a `?task=` switch; data access is hand-written SQL through a
> single PDO wrapper (§4, §6). This keeps the backend tiny but means conventions are enforced by
> discipline, not by a framework — see [Chapter 09](09-chapter-backend-architecture-and-api-reference.md).

---

## 2. System topology

The browser runs the Next.js app. All dynamic data flows through the PHP API at
`NEXT_PUBLIC_API_BASE` (default `http://localhost/api/v1/`, `src/lib/api.ts:11`). The PHP layer
is the only component that touches MySQL and the only component that talks to the external
services. The 3D builder's **catalog** (vehicles, lights, upfits) does not currently hit the
backend at all — it is served from a client-side mock module (§7).

```mermaid
flowchart TB
    subgraph Client["Browser"]
        UI["Next.js app (React 19)<br/>pages, 3D builder, dashboards"]
        APIc["src/lib/api.ts<br/>fetch + JWT from localStorage"]
        MW["src/middleware.ts<br/>edge route guard (ng_auth cookie)"]
        Mock["src/lib/api/mockApi.ts<br/>builder catalog (mock)"]
    end
    subgraph Server["PHP REST API (api/v1/*.php)"]
        EP["auth / orders / jobs / dashboard<br/>?task= routing"]
        Libs["libs/*.class.php<br/>User, Order, Dashboard"]
        Out["Output.class.php<br/>JSON envelope"]
        PDO["PDOClass<br/>singleton PDO"]
    end
    DB[("MySQL")]
    Odoo["Odoo CRM<br/>(XML-RPC)"]
    S3["AWS S3<br/>(photo storage)"]
    Google["Google OAuth<br/>(tokeninfo)"]

    UI --> APIc
    UI -.catalog.-> Mock
    APIc -->|HTTPS + Bearer JWT| EP
    MW -.gates.-> UI
    EP --> Libs --> PDO --> DB
    Libs --> Out
    Libs -->|order created / updated| Odoo
    Libs -->|photo upload| S3
    Libs -->|google_login| Google
```

### 2.1 Integration inventory

Every external service is reached **only from the PHP backend**, configured exclusively through
the backend `.env` file (`builder-backend/init.php:17` loads it via `phpdotenv`).

| Integration | Purpose | Where configured | Where invoked |
|-------------|---------|------------------|---------------|
| **MySQL** | Primary datastore (orders, jobs, users, components, photos) | `.env`: `DB_HOST`, `DB_USER`, `DB_PASS`, `DB_DATABASE` (`builder-backend/init.php:19`) | `libs/PDOClass.class.php:28` |
| **AWS S3** | Stores engineer-uploaded job photos | `.env`: `BUCKET`, `BUCKET_REGION`, `BUCKET_IK`, `BUCKET_ID` (`builder-backend/libs/S3Bucket.php:42`) | `S3Bucket::uploadData` (`S3Bucket.php:125`), called from job photo upload (`api/v1/jobs.php:190`) |
| **Odoo CRM** | Pushes each order as a `crm.lead`, syncs status changes & engineer updates | `.env`: `ODOO_URL`, `ODOO_DB`, `ODOO_USERNAME`, `ODOO_PASSWORD` (`builder-backend/libs/OdooMig.class.php:62`) | `OdooMig` hooks from `libs/Order.class.php:103` (created), `:254` (cancelled), `:355` (claimed) |
| **Google OAuth** | Sign-in / sign-up via Google ID token | `.env`: `GOOGLE_CLIENT_ID` (`builder-backend/libs/User.class.php:468`) | `User::googleLogin` → `oauth2.googleapis.com/tokeninfo` (`User.class.php:469`) |
| **Email (SMTP/`mail()`)** | Password-reset links | PHP `mail()` + `APP_WEBSITE` base URL (`User.class.php:499`, `:510`) | `User::requestPasswordReset` |

> **Note — S3 credentials are environment-conditional.** `S3Bucket` selects between a
> Backblaze-B2-style config and a default AWS config; the AWS branch reads `BUCKET_REGION`,
> `BUCKET_IK`, `BUCKET_ID` (`S3Bucket.php:42`). The integration mechanics, failure behavior, and
> credential rotation are documented in [Chapter 14](14-chapter-integrations.md).

> **Warning — Odoo sync is fire-and-forget.** Every Odoo call in `Order` is wrapped in a
> `try/catch` that only `error_log`s on failure (`Order.class.php:106`, `:256`, `:358`). A CRM
> outage never blocks an order; it silently drops the sync. There is no retry queue. Tracked in
> [Chapter 16](16-chapter-roadmap-known-gaps-and-glossary.md).

---

## 3. The API contract

The frontend and backend agree on three conventions: **how the base URL is formed**, **how
authentication is attached**, and **how every response is shaped**.

### 3.1 Base URL and JWT attachment (frontend side)

`src/lib/api.ts` is the single client gateway. The base URL is read once from the environment,
with any trailing slash stripped so callers always pass a leading-slash path
(`src/lib/api.ts:11`):

```ts
const API_BASE = (process.env.NEXT_PUBLIC_API_BASE ?? "").replace(/\/$/, "");
```

Every request goes through one helper, `apiRequest`, which attaches the JWT (read from
`localStorage` under the `token` key) as a Bearer header unless the call is marked `public`
(`src/lib/api.ts:160`, `:171`):

```ts
if (!isPublic) {
    const token = getToken();
    if (token) headers["Authorization"] = `Bearer ${token}`;
}
const res = await fetch(`${API_BASE}${path}`, { ...rest, headers });
```

Two behaviors are worth noting:

- **Auth-expiry broadcast.** If the parsed body contains `auth === false`, the helper dispatches
  a `ng:auth-expired` window event so `AuthContext` can log the user out
  (`src/lib/api.ts:185`). This matches the backend's envelope, which sets `auth: false` on token
  failures (§4, `User.class.php:388`).
- **Public calls.** Login, signup, password reset, and the stage list pass `public: true` so no
  token is attached (`src/lib/api.ts:389`, `:417`).

The token itself is written by `AuthContext` on login/signup into **both** `localStorage` (key
`token`, consumed by `api.ts`) and a cookie (`ng_auth`, consumed by middleware) — see §5 and
`src/context/AuthContext.tsx:78`, `:80`, `:90`.

### 3.2 `?task=` routing (backend side)

The backend has no router. Each domain is a single PHP script under `api/v1/`
(`auth.php`, `orders.php`, `jobs.php`, `dashboard.php`), and the operation is selected by a
`task` query parameter dispatched through a `switch` (`builder-backend/api/v1/auth.php:24`):

```php
$task = trim($_GET['task'] ?? '');
switch ($task) {
    case 'login':  /* ... */ break;
    case 'signup': /* ... */ break;
    default: Output::error("Unknown task: {$task}", [], 404);
}
```

So a frontend call such as `fetchOrders()` → `"/orders.php?task=list"` (`src/lib/api.ts:439`)
resolves to `orders.php`, `case 'list'` (`api/v1/orders.php:58`). The full endpoint catalogue
lives in [Chapter 09](09-chapter-backend-architecture-and-api-reference.md).

### 3.3 The JSON envelope

Every endpoint replies through `Output`, which guarantees a consistent shape
(`builder-backend/libs/Output.class.php:45`):

```php
$payload = [
    "success"  => $status === 'success',
    "status"   => $status,
    "code"     => $statusCode,
    "message"  => $message,
    "data"     => $data,
];
```

The frontend mappers read straight off this contract — e.g. `fetchOrders` reads
`json.data.orders` (`src/lib/api.ts:441`), `fetchDashboardSummary` reads `json.data`
(`src/lib/api.ts:1389`). On the failure side, `apiRequest` throws using `data.message`
(`src/lib/api.ts:190`), which is the same `message` field the envelope always carries.

> **Note:** `Output::json()` emits a raw array verbatim (`Output.class.php:29`); some endpoints
> (e.g. `auth.php`) pass a pre-built `['success' => ..., 'data' => ...]` array from the `User`
> class rather than calling `Output::success`. Both paths produce the same top-level keys the
> client depends on.

---

## 4. Authentication, end to end

Authentication is JWT-based. The backend signs a token; the frontend stores it in two places for
two different consumers.

- **Issuance.** On successful login/signup/Google login, `User::generateToken` signs an HS256
  JWT with claims `sub`, `email`, `role`, `iat`, `exp` and a 24-hour TTL
  (`builder-backend/libs/User.class.php:331`, `:26`). `JWT_SECRET` comes from `.env`
  (`User.class.php:33`).
- **Transport.** The client stores the token in `localStorage` (for `api.ts` Bearer headers) and
  in the `ng_auth` cookie (for middleware), then attaches `Authorization: Bearer <jwt>` on every
  protected request (§3.1).
- **Verification.** Protected endpoints call `User::verifyUser`, which extracts the Bearer token
  from the `Authorization` header, decodes/validates it, and re-loads the user row to confirm the
  account is still `active` (`User.class.php:366`, `:377`, `:394`). The decoded `sub`/`role` then
  drive ownership and role checks (e.g. `orders.php:40`, `jobs.php:39`).

> **Note — defence in depth, not at the edge.** Middleware only checks for the *presence* of the
> `ng_auth` cookie (§5); it does **not** verify the signature. The cryptographic check happens at
> the PHP layer on every protected call (`User::verifyToken`, `User.class.php:348`). The full auth
> story — Google OAuth, password reset, role matrix — is [Chapter 13](13-chapter-authentication-and-authorization.md).

### 4.1 A typical authenticated request

```mermaid
sequenceDiagram
    participant B as Browser (React)
    participant A as src/lib/api.ts
    participant E as PHP endpoint (orders.php)
    participant U as User::verifyUser
    participant O as Order class
    participant P as PDOClass
    participant M as MySQL

    B->>A: fetchOrders()
    A->>A: attach Bearer JWT (localStorage)
    A->>E: GET /orders.php?task=list
    E->>U: verifyUser() (decode + reload user)
    U-->>E: { sub, role } (or auth:false → 401)
    E->>O: getOrdersByUser(userId)
    O->>P: query(sql, params)
    P->>M: prepared statement
    M-->>P: rows
    P-->>O: fetchAll()
    O-->>E: { success, data: { orders } }
    E->>E: Output::json(envelope)
    E-->>A: 200 { success, status, code, message, data }
    A->>A: mapOrder() per row
    A-->>B: Order[]
```

The data-access leg is uniform: every class method goes through the `PDOClass` singleton, which
prepares and **type-binds** each parameter (`PDOClass.class.php:57`) so integer values like
`LIMIT`/`OFFSET`/IDs bind as `PDO::PARAM_INT` rather than quoted strings. The PDO instance is
created once with `ATTR_EMULATE_PREPARES => false` and a persistent connection
(`PDOClass.class.php:26`, `:23`). The inferred schema these queries imply is documented in
[Chapter 12](12-chapter-data-model-and-database.md).

> **Warning — query failures are swallowed.** `PDOClass::query` catches `PDOException` and
> returns `false` rather than throwing (`PDOClass.class.php:81`). Callers that don't check the
> return can silently treat a failed query as "no rows". Noted in [Chapter 16](16-chapter-roadmap-known-gaps-and-glossary.md).

---

## 5. Route protection at the edge

`src/middleware.ts` runs on every request (except static assets, per its `matcher`,
`src/middleware.ts:65`) and gates navigation based on the `ng_auth` cookie.

```ts
const cookie = request.cookies.get("ng_auth");
const isAuthenticated = Boolean(cookie?.value);
const isProtected = PROTECTED_PREFIXES.some(p => pathname.startsWith(p));
if (isProtected && !isAuthenticated) {
    const loginUrl = new URL("/auth", request.url);
    loginUrl.searchParams.set("redirect", pathname);
    return NextResponse.redirect(loginUrl);
}
```
— `src/middleware.ts:44`

- **Protected prefixes:** `/dashboard`, `/orders`, `/track`, `/fleet`, `/engineer`, `/builder`,
  `/settings` (`src/middleware.ts:21`). Hitting any of these without the cookie redirects to
  `/auth` with a `redirect` query param.
- **Auth-only routes:** `/auth` (`src/middleware.ts:32`). An already-authenticated user is
  bounced to `/dashboard`.

The cookie value is the raw JWT; the file's own comments note that signature verification at the
edge would require adding `jose` (`src/middleware.ts:42`). As it stands, the edge check is a
presence gate and the real authorization is the per-request PHP check (§4).

> **Warning:** Because the edge gate trusts cookie *presence*, a stale or tampered `ng_auth`
> cookie still lets a user reach a protected page shell; the page's own data calls then fail at
> the PHP layer and trigger the `ng:auth-expired` logout (§3.1). This split is intentional but
> worth understanding when debugging "logged-in but no data" states.

---

## 6. The request lifecycle, end to end

Putting §3–§5 together, a single authenticated data fetch traverses these stages:

1. **Edge gate.** Middleware confirms `ng_auth` exists for the target route, else redirects to
   `/auth` (`src/middleware.ts:49`).
2. **Client call.** A page calls a typed function in `api.ts`; `apiRequest` attaches the Bearer
   JWT and `fetch`es `${API_BASE}${path}` (`src/lib/api.ts:176`).
3. **Endpoint dispatch.** The PHP script bootstraps via `init.php` (loads `.env`, instantiates
   `$USCl`/`$S3Cl`, sets CORS headers — `builder-backend/init.php:36`, `:62`), then switches on
   `?task=`.
4. **Auth + authorization.** `verifyUser` validates the token and yields `sub`/`role`; endpoints
   apply ownership/role rules (customers see only their own orders, `orders.php:80`; jobs require
   engineer/admin, `jobs.php:43`).
5. **Domain logic.** A `libs/*.class.php` method runs hand-written SQL through `PDOClass` and may
   fire an integration hook (Odoo on order created, S3 on photo upload).
6. **Envelope out.** The result is wrapped by `Output` into the standard JSON shape and emitted
   (`Output.class.php:45`).
7. **Map + render.** `api.ts` maps the snake_case envelope into camelCase UI types
   (e.g. `mapOrder`, `src/lib/api.ts:249`) and React renders.

---

## 7. The builder catalog mock boundary

There is one significant place where the frontend does **not** call the backend. The 3D builder's
catalog — the lists of selectable vehicles, lights, upfits, backgrounds, time-of-day presets, and
light-pattern/preset definitions — is served entirely from `src/lib/api/mockApi.ts`, an in-memory
module with simulated latency (`MOCK_VEHICLES` at `src/lib/api/mockApi.ts:26`, `fetchVehicles` at
`:375`).

`BuilderProvider` loads the catalog from that mock module, not from `api.ts`
(`src/components/builder/BuilderContext.tsx:23`, `:115`):

```ts
await Promise.all([
    fetchVehicles(),
    fetchLights(),
    fetchUpfits(),
    // ...backgrounds, time-of-day, patterns, presets
]);
```

By contrast, **orders, jobs, dashboard, profile, and stages are real** API calls in `api.ts`. A
few `api.ts` functions are also still mocked pending their backend endpoints — `fetchDashboardStats`
(`src/lib/api.ts:493`), `fetchFleet` (`:503`), `fetchActivity` (`:518`), `exportOrderPdf`
(`:534`), and `updateProfile` (`:540`) — each carries a `// TODO` pointing at its intended real
endpoint.

> **Note:** The saved builder *configuration* (the `config_json` the user persists on an order) is
> real and round-trips through the backend via `createBuilderOrder` / `updateBuilderOrderConfig`
> (`src/lib/api.ts:901`, `:942`). Only the **selectable catalog** is mocked. The complete
> mock-vs-real inventory is consolidated in [Chapter 16](16-chapter-roadmap-known-gaps-and-glossary.md).

---

## See also
**Why this exists →** [Chapter 00 — Executive Overview](00-chapter-executive-overview.md) — the business rationale for the platform this architecture serves.

- [Chapter 09 — Backend Architecture & API Reference](09-chapter-backend-architecture-and-api-reference.md) — `?task=` routing, the envelope, and the full endpoint catalogue.
- [Chapter 10 — Frontend Application & Routing](10-chapter-frontend-application-and-routing.md) — the Next.js route map, navigation shell, and API client in depth.
- [Chapter 12 — Data Model & Database](12-chapter-data-model-and-database.md) — the MySQL schema the PDO queries imply.
- [Chapter 14 — Integrations](14-chapter-integrations.md) — Odoo, S3, Google OAuth, and email mechanics, triggers, and failure behavior.
- [Chapter 15 — Deployment & Operations](15-chapter-deployment-and-operations.md) — environments, ports, and the `.env`/`NEXT_PUBLIC_API_BASE` configuration.
