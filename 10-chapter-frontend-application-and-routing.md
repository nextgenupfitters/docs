# Chapter 10 — Frontend Application & Routing

> This chapter is the technical map of the Next.js (App Router) frontend: how routes are
> grouped, how the navigation shell is assembled, how routes are gated at the edge and on the
> client, how the auth token is stored and forwarded, and what the API client exposes.

**Audience:** Engineers maintaining or extending the frontend application shell, routing, or
the API client.
**Prerequisites:** [Chapter 05 — System Architecture](05-chapter-system-architecture.md);
familiarity with the Next.js App Router (route groups, `layout.tsx`, middleware) and React
Context. For the user-facing view of the screens this chapter wires together, read
[Chapter 03 — The Configurator Experience](03-chapter-the-configurator-experience.md) and
[Chapter 04 — Tracking, Engineer & Dashboards](04-chapter-tracking-engineer-and-dashboards.md).
**In this chapter:**
- The route tree under `src/app` and its two route groups
- The navigation shell — `DashboardLayout`, `Sidebar`, `Topbar`
- Route protection: the edge middleware and the client-side group guard
- Client auth & token handling in `AuthContext`
- The API client: base URL, token attachment, expired-token handling, and a full function index

---

## 1. Application structure at a glance

The frontend is a Next.js App Router application. The root layout
(`src/app/layout.tsx:12`) wraps the entire tree in two providers — `ThemeProvider` then
`AuthProvider` — and is the only layout that renders `<html>`/`<body>`:

```tsx
<ThemeProvider>
    <AuthProvider>
        {children}
    </AuthProvider>
</ThemeProvider>
```
— `src/app/layout.tsx:16`

Below the root, routes are organized into two **route groups** (parenthesized directories that
do not appear in the URL):

| Route group | Directory | Purpose |
|-------------|-----------|---------|
| `(auth)` | `src/app/(auth)/` | Unauthenticated entry — the login/signup/forgot screen. |
| `(dashboard)` | `src/app/(dashboard)/` | All authenticated application screens; shares a client auth-guard layout. |

The public landing page (`src/app/page.tsx`) sits at the root and is in neither group.

```mermaid
flowchart TB
    Root["src/app/layout.tsx<br/>ThemeProvider + AuthProvider"]
    Root --> Landing["page.tsx — / (landing)"]
    Root --> AuthGroup["(auth) group"]
    Root --> DashGroup["(dashboard) group<br/>layout.tsx (auth guard)"]
    AuthGroup --> Auth["/auth — login / signup / forgot"]
    DashGroup --> Dash["/dashboard"]
    DashGroup --> Build["/builder"]
    DashGroup --> Orders["/orders"]
    DashGroup --> Track["/track"]
    DashGroup --> Eng["/engineer (+ /[jobId], /[jobId]/update)"]
    DashGroup --> Fleet["/fleet (+ /[id])"]
    DashGroup --> Profile["/profile"]
```

### 1.1 Route inventory

Every route file under `src/app` is listed below. The **Protected?** column reflects the edge
middleware in `src/middleware.ts` (§3.1); routes whose prefix is **not** in the protected list
are reachable without a session.

| Path | Route file | Purpose | Protected? |
|------|-----------|---------|-----------|
| `/` | `src/app/page.tsx` | Public landing page + `StartWizard` (vehicle/build/tier pre-selection → builder). | No |
| `/auth` | `src/app/(auth)/auth/page.tsx` | Login, signup, and forgot-password screen. | No (auth-only — §3.1) |
| `/dashboard` | `src/app/(dashboard)/dashboard/page.tsx` | Role-aware home: summary stats, activity feed, work snapshot, charts. | Yes |
| `/builder` | `src/app/(dashboard)/builder/page.tsx` | The 3D configurator (Chapter 06). | Yes |
| `/orders` | `src/app/(dashboard)/orders/page.tsx` | Customer order list + detail panel. | Yes |
| `/track` | `src/app/(dashboard)/track/page.tsx` | Live build-tracking view for a single order. | Yes |
| `/engineer` | `src/app/(dashboard)/engineer/page.tsx` | Engineer workboard (available + my jobs). | Yes |
| `/engineer/[jobId]` | `src/app/(dashboard)/engineer/[jobId]/page.tsx` | Single job detail for an engineer. | Yes |
| `/engineer/[jobId]/update` | `src/app/(dashboard)/engineer/[jobId]/update/page.tsx` | Log a progress update / upload photos. | Yes |
| `/fleet` | `src/app/(dashboard)/fleet/page.tsx` | Vehicle fleet list. | Yes |
| `/fleet/[id]` | `src/app/(dashboard)/fleet/[id]/page.tsx` | Single fleet-unit detail. | Yes |
| `/profile` | `src/app/(dashboard)/profile/page.tsx` | Profile, security, and preferences tabs. | Yes |
| `/example` | `src/app/(dashboard)/example/page.tsx` | Legacy/scratch dashboard built on the mocked API helpers. | Yes |

> **Note — `/example` is not navigable from the UI.** It is an earlier dashboard variant wired
> to the mocked helpers (`fetchDashboardStats`, `fetchFleet`, `fetchActivity`) and is not
> linked from the `Sidebar`. It is protected only incidentally because `/example` is **not**
> in the protected-prefix list — it sits inside `(dashboard)` so the client guard (§3.2)
> covers it, but the edge middleware does not. Treated as dead/legacy code in
> [Chapter 16](16-chapter-roadmap-known-gaps-and-glossary.md).

> **Warning — `/track` and `/fleet` have no edge protection in practice for `/fleet/[id]`.**
> Both `/track` and `/fleet` prefixes *are* in the middleware list, so they redirect when
> unauthenticated. They are reachable in the UI only indirectly — the `Sidebar` currently
> comments out the **Track Upfit** and **Fleet** nav links (`src/components/layout/Sidebar.tsx:17`,
> `:20`). `/track` is instead reached via the `primaryAction`/links on other pages, and the
> `/fleet` page uses a local mock dataset rather than the `fetchFleet` API helper. Logged in
> Chapter 16.

---

## 2. The navigation shell

Authenticated screens render inside a shared shell composed of three components in
`src/components/layout/`. The shell is applied **per page**, not in the group layout, so each
page supplies its own title and call-to-action.

| Component | File | Responsibility |
|-----------|------|----------------|
| `DashboardLayout` | `src/components/layout/DashboardLayout.tsx:20` | Frame: sidebar + topbar + scrollable `<main>`; manages collapse and mobile-drawer state. |
| `Sidebar` | `src/components/layout/Sidebar.tsx:37` | Primary navigation, role-filtered links, user block, sign-out. |
| `Topbar` | `src/components/layout/Topbar.tsx:33` | Page title/breadcrumb, theme toggle, notifications, primary CTA. |

### 2.1 How pages use the shell

`DashboardLayout` accepts a `pageTitle`, an optional `primaryAction`, and a `noPadding` flag
(`src/components/layout/DashboardLayout.tsx:9`):

```tsx
interface DashboardLayoutProps {
    children: React.ReactNode;
    pageTitle: string;
    primaryAction?: { label: string; href: string; icon?: React.ReactNode };
    noPadding?: boolean;
}
```
— `src/components/layout/DashboardLayout.tsx:9`

Each page wraps its content and passes these props. Representative usages:

| Page | `pageTitle` | `primaryAction` | Other |
|------|-------------|-----------------|-------|
| Builder | `"Builder"` | — | `noPadding` (canvas fills the area) — `src/app/(dashboard)/builder/page.tsx:14` |
| Orders | `"Orders"` | `New Order → /builder` | `src/app/(dashboard)/orders/page.tsx:289` |
| Track | `"Track Build"` | `All Orders → /orders` | `src/app/(dashboard)/track/page.tsx:197` |
| Profile | `"Profile"` | — | `src/app/(dashboard)/profile/page.tsx:762` |
| Engineer | `"Engineer Workboard"` | — | `src/app/(dashboard)/engineer/page.tsx:236` |
| Job update | `"Log Update"` | `Submit → #` | `src/app/(dashboard)/engineer/[jobId]/update/page.tsx:295` |

`primaryAction` is rendered by the `Topbar` as a primary button; when omitted, the topbar falls
back to a default **Builder** button linking to `/#builder`
(`src/components/layout/Topbar.tsx:262`).

> **Note — `noPadding`.** The builder page sets `noPadding` so the WebGL canvas fills the
> entire `<main>` area instead of sitting inside the default `p-8` padding
> (`src/components/layout/DashboardLayout.tsx:101`).

### 2.2 Sidebar — role-filtered navigation

The sidebar's nav config is two static arrays — `NAV_MAIN` and `NAV_BOTTOM`
(`src/components/layout/Sidebar.tsx:14`, `:23`). Links carry an optional `roles` array; an item
renders only if it has no `roles` restriction or the current `user.role` is in the list:

```tsx
{ label: "Engineer", href: "/engineer", icon: Wrench, roles: ["engineer", "admin"] },
```
— `src/components/layout/Sidebar.tsx:19`

The filter is applied at render time against `useAuth().user?.role`
(`src/components/layout/Sidebar.tsx:135`). Active-link highlighting compares the current
`usePathname()` against each `href` (exact match or prefix, `Sidebar.tsx:41`). The user block
shows `user.name` and `agencyCode · role`, and the sign-out button calls
`useAuth().logout()` (`Sidebar.tsx:185`).

> **Warning — Builder nav link points at the landing anchor.** `NAV_MAIN`'s Builder entry
> links to `/#builder` (`src/components/layout/Sidebar.tsx:18`), and the topbar's default CTA
> does the same (`Topbar.tsx:264`) — both target the landing page anchor rather than the
> `/builder` route. The actual builder route is `/builder`, reached from the `StartWizard` on
> the landing page (`src/app/page.tsx:275`) and from page CTAs such as Orders' **New Order**.
> Track and Fleet links are commented out (`Sidebar.tsx:17`, `:20`). See Chapter 16.

### 2.3 Topbar — theme, notifications, CTA

`Topbar` reads the theme from `useTheme()` and renders a toggle, a notifications dropdown, and
the primary CTA (`src/components/layout/Topbar.tsx:39`). The notifications list is currently an
empty mock array (`Topbar.tsx:18`) — the bell renders but shows no items. The mobile hamburger
(`onMobileMenuOpen`) is hidden on desktop via the responsive CSS injected by `DashboardLayout`
(`DashboardLayout.tsx:110`).

---

## 3. Route protection

Protection is enforced in **two** independent layers: the edge middleware (server-side, runs on
every matching request) and a client-side guard layout inside the `(dashboard)` group.

```mermaid
flowchart TD
    Req["Incoming request"] --> MW{"middleware.ts<br/>matches path?"}
    MW -->|"static / assets / api"| Skip["Pass through"]
    MW -->|"app route"| Cookie{"ng_auth cookie<br/>present?"}
    Cookie -->|"protected prefix<br/>& no cookie"| RedirAuth["redirect → /auth?redirect=path"]
    Cookie -->|"/auth & has cookie"| RedirDash["redirect → /dashboard"]
    Cookie -->|"otherwise"| Page["render route"]
    Page --> Group{"in (dashboard)?"}
    Group -->|yes| Guard{"client guard<br/>isAuthenticated?"}
    Guard -->|"loading"| Spin["show spinner"]
    Guard -->|no| ClientRedir["router.replace('/auth')"]
    Guard -->|yes| Render["render page + shell"]
    Group -->|no| Render
```

### 3.1 Edge middleware

`src/middleware.ts` reads the `ng_auth` cookie and gates routes by prefix. Presence of the
cookie is treated as "authenticated" — the value is the raw JWT, but the middleware does **not**
verify the signature (it documents how to add `jose` if needed, `src/middleware.ts:42`).

```ts
const PROTECTED_PREFIXES = [
    "/dashboard", "/orders", "/track", "/fleet",
    "/engineer", "/builder", "/settings",
];
const AUTH_ONLY_ROUTES = ["/auth"];
```
— `src/middleware.ts:21`, `:32`

Behavior:
- A request to a **protected prefix without** the cookie is redirected to
  `/auth?redirect=<originalPath>` (`src/middleware.ts:49`). The `redirect` query is consumed by
  the auth page after a successful login (§4).
- A request to `/auth` **with** the cookie is redirected to `/dashboard`
  (`src/middleware.ts:57`) — authenticated users cannot see the login screen.
- The matcher excludes `_next/static`, `_next/image`, `favicon.ico`, `assets`, and `api`
  (`src/middleware.ts:65`), so static files and asset fetches are never gated.

> **Note — `/settings` is listed but has no route.** `PROTECTED_PREFIXES` includes `/settings`
> (`src/middleware.ts:28`), but there is no `src/app/(dashboard)/settings/` route — settings
> live under the `/profile` page's "preferences" tab. Harmless, but noted in Chapter 16.

### 3.2 Client-side group guard

The `(dashboard)` group layout re-checks auth on the client and is where the loading state
lives (the edge cookie check cannot await the client's `AuthContext` hydration):

```tsx
useEffect(() => {
    if (!isLoading && !isAuthenticated) {
        router.replace("/auth");
    }
}, [isLoading, isAuthenticated, router]);
```
— `src/app/(dashboard)/layout.tsx:18`

While `AuthContext` is hydrating (`isLoading`), the layout renders a centered spinner
(`src/app/(dashboard)/layout.tsx:25`); if unauthenticated it renders nothing and redirects.
This guards against the case where the cookie is present at the edge but client state has not
yet rehydrated, and vice versa. The `DashboardLayout` shell is applied **inside** each page,
not in this layout, so each page controls its own `pageTitle`/`primaryAction` (§2.1).

---

## 4. Client auth & token handling

`src/context/AuthContext.tsx` owns the client session. It deliberately stores the token in
**three** places, each serving a different consumer:

| Key | Storage | Consumer | Source |
|-----|---------|----------|--------|
| `token` | `localStorage` | The API client (`src/lib/api.ts` reads this on every request). | `AuthContext.tsx:78` |
| `ng_user` | `localStorage` | Cached profile for instant rehydration on reload. | `AuthContext.tsx:79` |
| `ng_auth` | cookie (`SameSite=Lax`, 30d) | The edge middleware (§3.1) — cookies are the only state visible at the edge. | `AuthContext.tsx:80` |

On mount, the provider rehydrates from `localStorage` and re-sets the cookie; on any parse
failure it clears all three (`AuthContext.tsx:157`). `persist()` writes all three on login and
signup (`AuthContext.tsx:173`); `logout()` clears them and hard-navigates to `/auth`
(`AuthContext.tsx:252`).

### 4.1 Dual login signatures

`login` accepts **either** an object **or** two positional arguments — both are normalized
before the request, preserving an older call style used by some components:

```ts
type LoginArgs =
    | [payload: { email: string; password: string }]
    | [email: string, password: string];
// ...
const email    = typeof args[0] === "string" ? args[0] : args[0].email;
const password = typeof args[0] === "string" ? (args[1] as string) : args[0].password;
```
— `src/context/AuthContext.tsx:44`, `:184`

Both `login` and `signup` POST directly to `auth.php` (not through the API client) and call
`persist()` on success (`AuthContext.tsx:188`, `:221`). The context also exposes legacy aliases
— `isAuthenticated` mirrors `isAuthed` (`AuthContext.tsx:279`), and `updateUser` patches the
cached profile in place (`AuthContext.tsx:266`).

After a successful login on the auth page, the user is sent to the `redirect` query (set by the
middleware, §3.1) or to `/dashboard` (`src/app/(auth)/auth/page.tsx:69`).

> **Note — `useAuth()` no longer throws.** The hook returns a non-null default context when used
> outside a provider (`AuthContext.tsx:291`), so screens in route groups that lack an
> `AuthProvider` degrade gracefully rather than crashing with a blank page.

### 4.2 The expired-token event

When the backend signals an invalid/expired token, the API client dispatches a global
`ng:auth-expired` event (§5.2). `AuthContext` listens for it and logs the user out:

```tsx
useEffect(() => {
    const handleAuthExpired = () => logout();
    window.addEventListener("ng:auth-expired", handleAuthExpired);
    return () => window.removeEventListener("ng:auth-expired", handleAuthExpired);
}, [logout]);
```
— `src/context/AuthContext.tsx:259`

This decouples the API layer (which has no React context) from session teardown — the API
client only needs to know how to fire the event.

---

## 5. The API client (`src/lib/api.ts`)

`src/lib/api.ts` is the single wrapper for all backend calls. It defines the UI-facing data
shapes (camelCase), the mappers that translate the backend's snake_case envelopes, and one
exported function per endpoint.

### 5.1 Base URL & token attachment

The base URL is read from `NEXT_PUBLIC_API_BASE` with any trailing slash stripped
(`src/lib/api.ts:11`). All requests go through `apiRequest<T>()`, which sets JSON headers and —
unless the call is marked `public` — attaches the bearer token read from `localStorage.token`:

```ts
if (!isPublic) {
    const token = getToken();
    if (token) headers["Authorization"] = `Bearer ${token}`;
}
const res = await fetch(`${API_BASE}${path}`, { ...rest, headers });
```
— `src/lib/api.ts:171`

`getToken()` reads `localStorage.getItem("token")` (the key written by `AuthContext`) and is
SSR-safe (`src/lib/api.ts:152`). Auth wrappers (`authLogin`, `authSignup`,
`requestPasswordReset`) and the public `fetchStages` pass `public: true` so no token is attached
(`src/lib/api.ts:388`, `:413`).

### 5.2 Expired-token handling

`apiRequest` parses the JSON body for **both** success and error responses so it can inspect the
backend's `auth` flag. If the backend returns `auth: false`, it broadcasts the
`ng:auth-expired` event (consumed by `AuthContext`, §4.2) before throwing:

```ts
if (data.auth === false && typeof window !== "undefined") {
    window.dispatchEvent(new CustomEvent("ng:auth-expired"));
}
if (!res.ok) {
    throw new Error(`[API ${res.status}] ${path} — ${String(data.message ?? res.statusText)}`);
}
```
— `src/lib/api.ts:185`

### 5.3 Function index, by domain

Every exported function in `src/lib/api.ts`, grouped by domain. The **Endpoint** column is the
backend task (relative to `API_BASE`); functions with **(mock)** do not call the backend yet and
return hard-coded data — see Chapter 16.

#### Auth

| Function | Endpoint | Source |
|----------|----------|--------|
| `authLogin(email, password)` | `POST /auth.php?task=login` (public) | `src/lib/api.ts:388` |
| `authSignup(data)` | `POST /auth.php?task=signup` (public) | `src/lib/api.ts:394` |
| `requestPasswordReset(email)` | `POST /auth.php?task=forgot_password` (public) | `src/lib/api.ts:403` |

> **Note:** `AuthContext.login`/`signup` POST to `auth.php` directly (§4.1); these wrappers
> exist for callers that prefer the API client. The forgot-password screen uses
> `requestPasswordReset` (`src/app/(auth)/auth/page.tsx`).

#### Orders & stages

| Function | Endpoint | Source |
|----------|----------|--------|
| `fetchStages()` | `GET /orders.php?task=stages` (public; falls back to `FALLBACK_STAGES`) | `src/lib/api.ts:413` |
| `fetchOrders()` | `GET /orders.php?task=list` | `src/lib/api.ts:437` |
| `fetchOrderById(id)` | `GET /orders.php?task=detail&id={n}` | `src/lib/api.ts:448` |
| `createBuilderOrder(payload)` | `POST /orders.php?task=create` | `src/lib/api.ts:901` |
| `updateBuilderOrderConfig(id, configJson, name?)` | `POST /orders.php?task=update_config` | `src/lib/api.ts:942` |
| `exportOrderPdf(orderId)` | **(mock)** — logs and returns `{ url: "#" }` | `src/lib/api.ts:534` |

#### Tracking

| Function | Endpoint | Source |
|----------|----------|--------|
| `fetchUpfitTracking(id)` | `GET /orders.php?task=detail&id={n}` + `fetchStages()` in parallel → `UpfitTracking` | `src/lib/api.ts:472` |

#### Dashboard

| Function | Endpoint | Source |
|----------|----------|--------|
| `fetchDashboardSummary()` | `GET /dashboard.php?task=summary` (role-aware union) | `src/lib/api.ts:1385` |
| `fetchDashboardActivity(limit?)` | `GET /dashboard.php?task=activity&limit={n}` | `src/lib/api.ts:1393` |
| `fetchDashboardSnapshot(limit?)` | `GET /dashboard.php?task=orders_snapshot&limit={n}` | `src/lib/api.ts:1401` |
| `fetchChartData(months?)` | `GET /dashboard.php?task=chart_data&months={n}` | `src/lib/api.ts:1409` |
| `fetchDashboardStats()` | **(mock)** — legacy stat tile data | `src/lib/api.ts:493` |
| `fetchActivity()` | **(mock)** — legacy activity feed | `src/lib/api.ts:518` |

#### Fleet

| Function | Endpoint | Source |
|----------|----------|--------|
| `fetchFleet()` | **(mock)** — hard-coded fleet units | `src/lib/api.ts:503` |

#### Engineer / jobs

| Function | Endpoint | Source |
|----------|----------|--------|
| `fetchAvailableJobs()` | `GET /jobs.php?task=available` | `src/lib/api.ts:706` |
| `fetchMyJobs()` | `GET /jobs.php?task=mine` | `src/lib/api.ts:717` |
| `fetchJobDetail(id)` | `GET /jobs.php?task=detail&id={n}` + `fetchStages()` → `JobDetail` | `src/lib/api.ts:728` |
| `claimJob(id)` | `POST /jobs.php?task=claim` | `src/lib/api.ts:761` |
| `startTimer(id)` | `POST /jobs.php?task=start_timer` | `src/lib/api.ts:771` |
| `stopTimer(id)` | `POST /jobs.php?task=stop_timer` → `TimerResult` | `src/lib/api.ts:781` |
| `submitJobUpdate(payload)` | `POST /jobs.php?task=submit_update` | `src/lib/api.ts:803` |
| `uploadJobPhotos(id, updateId, photos)` | `POST /jobs.php?task=upload_photos` (base64 data URIs) | `src/lib/api.ts:824` |
| `setEstimatedHours(id, hours)` | `POST /jobs.php?task=set_est_hours` | `src/lib/api.ts:854` |

#### Profile / settings

| Function | Endpoint | Source |
|----------|----------|--------|
| `fetchProfile()` | `GET /profile.php?task=me` | `src/lib/api.ts:1034` |
| `saveProfile(fields)` | `POST /profile.php?task=update` | `src/lib/api.ts:1042` |
| `changePassword(payload)` | `POST /profile.php?task=change_password` | `src/lib/api.ts:1066` |
| `fetchSettings()` | `GET /profile.php?task=get_settings` | `src/lib/api.ts:1077` |
| `saveSettings(fields)` | `POST /profile.php?task=update_settings` | `src/lib/api.ts:1085` |
| `updateProfile(data)` | **(mock)** — legacy; superseded by `saveProfile` | `src/lib/api.ts:540` |

> **Warning — six mocked functions ship in the client.** `fetchDashboardStats`, `fetchFleet`,
> `fetchActivity`, `exportOrderPdf`, and `updateProfile` return hard-coded data (each carries a
> `TODO` pointing at the intended endpoint). They back the legacy `/example` page and the
> `/fleet` list. The full mock-vs-real surface is catalogued in
> [Chapter 16](16-chapter-roadmap-known-gaps-and-glossary.md).

---

## See also
**Why this exists →** [Chapter 03 — The Configurator Experience](03-chapter-the-configurator-experience.md) — the user journey through the screens this chapter wires; [Chapter 04 — Tracking, Engineer & Dashboards](04-chapter-tracking-engineer-and-dashboards.md) — the day-to-day use of the protected dashboards.

- [Chapter 05 — System Architecture](05-chapter-system-architecture.md) — where the frontend sits in the whole-system picture and how it talks to the backend.
- [Chapter 06 — The 3D Builder Engine](06-chapter-3d-builder-engine.md) — what the `/builder` route mounts.
- [Chapter 09 — Backend Architecture & API Reference](09-chapter-backend-architecture-and-api-reference.md) — the `?task=` endpoints the API client calls.
- [Chapter 13 — Authentication & Authorization](13-chapter-authentication-and-authorization.md) — JWT issuance/validation and the full server-side auth picture behind this client.
- [Chapter 16 — Roadmap, Known Gaps & Glossary](16-chapter-roadmap-known-gaps-and-glossary.md) — the mocked API functions, the `/example` and commented-out nav links, and the unused `/settings` prefix noted here.
