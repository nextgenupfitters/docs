# Chapter 09 — Backend Architecture & API Reference

> This chapter is the technical reference for the server side of NextGen Upfitters: a
> framework-free PHP REST API. It explains the no-framework design, the `?task=` routing
> convention, the request bootstrap, the database wrapper, the JSON response envelope, the
> request-layer auth model — and then gives a complete, code-verified endpoint reference for
> all four endpoint files.

**Audience:** Engineers maintaining the backend, and integrators calling the API.
**Prerequisites:** [Chapter 05 — System Architecture](05-chapter-system-architecture.md) for
the whole-system picture. For the business meaning of orders, jobs, and statuses (which this
chapter documents only at the wire level), read
[Chapter 02 — Business Logic & Workflow Flows](02-chapter-business-logic-and-workflow-flows.md) first.
**In this chapter:**
- The no-framework design and `?task=` switch routing
- The bootstrap (`init.php`), DB wrapper (`PDOClass`), and response envelope (`Output`)
- The request-layer auth model (Bearer JWT + role gates)
- The request lifecycle, end to end
- A full endpoint reference per domain: auth, orders, jobs, dashboard
- Runbook: adding a new endpoint task

---

## 1. Architecture at a glance

The backend is **vanilla PHP** — no Laravel, no Symfony, no router library. Each domain is a
single PHP file under `api/v1/`, reached directly by URL, and a `?task=` query parameter
selects the operation inside a `switch` statement. There are exactly four endpoint files:

| File | Domain | Audience | Source |
|------|--------|----------|--------|
| `auth.php` | Registration, login, password reset, token verification | Public + any logged-in user | `builder-backend/api/v1/auth.php` |
| `orders.php` | Customer-facing order lifecycle | Customers (with admin/engineer overrides) | `builder-backend/api/v1/orders.php` |
| `jobs.php` | Engineer-facing build/job workflow | Engineers and admins | `builder-backend/api/v1/jobs.php` |
| `dashboard.php` | Role-aware analytics and feeds | Any logged-in user | `builder-backend/api/v1/dashboard.php` |

All four follow the **same shape**, which is the single most important pattern to internalise:

1. `require_once __DIR__ . '/../../init.php';` — bootstrap everything.
2. Read `$task = trim($_GET['task'] ?? '')`.
3. (Usually) call `$USCl->verifyUser()` to authenticate, then a role gate.
4. `switch ($task)` — one `case` per operation.
5. Each case validates inputs, calls a **service-class** method, and emits the result through
   `Output`.

```mermaid
flowchart TB
    subgraph Client["Client"]
        Api["src/lib/api.ts<br/>fetch + Bearer token"]
    end
    subgraph Endpoints["api/v1/*.php (?task= switch)"]
        Auth["auth.php"]
        Ord["orders.php"]
        Job["jobs.php"]
        Dash["dashboard.php"]
    end
    subgraph Services["libs/ service classes"]
        USCl["User.class.php"]
        ORDCl["Order.class.php"]
        DBCl["Dashboard.class.php"]
    end
    DB[("MySQL")]
    Out["Output.class.php<br/>JSON envelope"]

    Api -->|"HTTP + ?task="| Endpoints
    Auth --> USCl
    Ord --> ORDCl
    Job --> ORDCl
    Dash --> DBCl
    Services -->|PDOClass| DB
    Endpoints --> Out
    Out -->|JSON| Api
```

> **Note — separation of concerns.** Endpoint files hold *no* business logic. They parse the
> request, enforce auth/roles, and delegate to a service class (`User`, `Order`, `Dashboard`).
> The service classes own all SQL and domain rules — documented in
> [Chapter 11](11-chapter-order-and-job-lifecycle-technical.md) (order/job logic) and
> [Chapter 13](13-chapter-authentication-and-authorization.md) (auth). This chapter documents
> the *request layer* — the wire contract — not the internals of those classes.

---

## 2. The bootstrap — `init.php`

Every endpoint's first line pulls in `builder-backend/init.php`, which prepares the runtime
before any routing happens (`builder-backend/init.php:1`):

1. **Read the raw JSON body once.** `$jsonInput = json_decode(file_get_contents("php://input"), true)`
   captures the request body as an associative array, made available to every endpoint as a
   global (`init.php:9`). This is why endpoints read inputs from `$jsonInput[...]` rather than
   `$_POST`.
2. **Load environment.** Composer's autoloader is required, then `Dotenv` loads `.env` — from a
   sibling `not_accessible` directory in production if present, otherwise from the repo root
   (`init.php:11`). DB credentials are promoted to constants `DB_HOST`, `DB_USER`, `DB_PASS`,
   `DB_DATABASE` (`init.php:19`).
3. **Load the libraries** — `PDOClass`, `Output`, `User`, `S3Bucket`, `Dashboard`, and the
   Odoo classes (`init.php:26`).
4. **Construct global service singletons** — `$USCl = new User()` and `$S3Cl = new S3Bucket()`
   (`init.php:36`). Endpoints reuse these via `global $USCl, $S3Cl, $jsonInput;`.
   (`Order` and `Dashboard` are instantiated per-request inside the endpoint that needs them.)
5. **Set error visibility by environment.** When `ENV === 'PROD'`, errors are hidden and logged;
   otherwise they are displayed (`init.php:43`).
6. **Emit CORS headers** allowing all origins and the `Authorization` header, and short-circuit
   `OPTIONS` pre-flight requests with a `200` (`init.php:62`).

> **Warning:** CORS is wide open — `Access-Control-Allow-Origin: *` together with
> `Access-Control-Allow-Credentials: true` (`init.php:62`). The combination is permissive and
> should be tightened to specific origins before production exposure. Logged in
> [Chapter 16](16-chapter-roadmap-known-gaps-and-glossary.md).

---

## 3. Database access — `PDOClass`

All SQL goes through `builder-backend/libs/PDOClass.class.php`, a thin **singleton** wrapper
around PDO. Service classes obtain it once (e.g. `$this->db = PDOClass::getInstance()`), so the
whole request shares a single connection.

### 3.1 Connection

The private constructor builds a MySQL DSN from the env constants and sets PDO options
(`PDOClass.class.php:16`):

```php
$options = [
    PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    PDO::ATTR_PERSISTENT         => true,
    PDO::ATTR_EMULATE_PREPARES   => false,
];
```
— `builder-backend/libs/PDOClass.class.php:20`

`ATTR_EMULATE_PREPARES => false` is deliberate: it forces native prepared statements so that
`PDO::PARAM_INT` is honoured and integers (e.g. `LIMIT`/`OFFSET`) are not quoted as strings
(`PDOClass.class.php:24`). The connection also disables `ONLY_FULL_GROUP_BY` for the session so
aggregate dashboard queries run (`PDOClass.class.php:31`).

> **Warning:** A failed DB connection calls `die(...)` with the raw error message
> (`PDOClass.class.php:33`) — fatal and outside the JSON envelope. See Chapter 16.

### 3.2 Query helpers

`query()` is the core method: it prepares the SQL, then binds each positional parameter with a
PDO type inferred from the PHP value (null/bool/int/string), so callers pass a flat array and
get correct typing for free (`PDOClass.class.php:57`). The convenience methods build on it:

| Method | Signature | Returns | Source |
|--------|-----------|---------|--------|
| `getInstance` | `static (): PDOClass` | The shared singleton | `:38` |
| `getConnection` | `(): PDO` | The underlying PDO handle | `:46` |
| `query` | `($sql, $params=[]): PDOStatement\|false` | Prepared+executed statement (or `false` on error) | `:57` |
| `fetch` | `($sql, $params=[]): array\|null` | First row, or `null` | `:86` |
| `fetchAll` | `($sql, $params=[]): array` | All rows (empty array on error) | `:92` |
| `execute` | `($sql, $params=[]): int\|false` | Affected row count, or `false` | `:98` |
| `lastInsertId` | `(): string` | Auto-increment id of the last insert | `:104` |
| `beginTransaction` / `commit` / `rollback` | `(): bool` | Transaction control | `:109`, `:114`, `:119` |

> **Warning:** `query()` swallows `PDOException` and returns `false` on error
> (`PDOClass.class.php:81`); `fetch`/`fetchAll`/`execute` then collapse that into `null`/`[]`/
> `false`. Callers cannot distinguish "no rows" from "query failed" without their own checks.
> See Chapter 16.

---

## 4. The response envelope — `Output`

Every response leaves through `builder-backend/libs/Output.class.php`, which sets the HTTP
status code, the `Content-Type: application/json` header, JSON-encodes the payload, and
`exit`s. There are three entry points:

| Method | Signature | Behaviour | Source |
|--------|-----------|-----------|--------|
| `success` | `($message, $data=[], $statusCode=200, $returnValue=false)` | Wraps data in the envelope with `status: "success"` | `:10` |
| `error` | `($message, $errors=[], $statusCode=400)` | Same envelope with `status: "error"` | `:20` |
| `json` | `($jsonData, $statusCode=200)` | Echoes a **raw** array verbatim (no envelope wrapping) | `:29` |

`success`/`error` produce a consistent envelope (`Output.class.php:49`):

```php
$payload = [
    "success"  => $status === 'success',
    "status"   => $status,          // "success" | "error"
    "code"     => $statusCode,      // mirrors the HTTP code
    "message"  => $message,
    "data"     => $data,
];
```
— `builder-backend/libs/Output.class.php:49`

> **Warning — two response shapes coexist.** Endpoints frequently call `Output::json($resp, …)`
> passing a service-class array directly (e.g. `Output::json($resp, $resp['success'] ? 200 : 401)`
> in `auth.php:48`). Those service arrays use keys like `success`, `message`, and `data`, but do
> **not** always include the `status`/`code` fields that `Output::success`/`error` add. So the
> JSON shape varies: enveloped responses (from `success`/`error`) carry all five keys; passthrough
> responses (from `json`) carry whatever the service returned. Integrators should treat `success`
> (boolean) and `data` as the stable contract and not rely on `status`/`code` always being present.
> The frontend client reads `res.success` / `res.data` accordingly (`src/lib/api.ts:160`). Logged
> in Chapter 16.

---

## 5. Request-layer auth & roles

Authentication is enforced **in the endpoint file**, not by middleware. The pattern is
identical across `orders.php`, `jobs.php`, and `dashboard.php`:

```php
$auth = $USCl->verifyUser();
if (!$auth['success']) {
    Output::json($auth, 401);
}
$userId = (int) $auth['data']['sub'];
$role   = $auth['data']['role'];
```
— `builder-backend/api/v1/orders.php:35`

`verifyUser()` (`builder-backend/libs/User.class.php:366`) extracts the bearer token from the
`Authorization: Bearer <token>` header (via `getallheaders()` or `$_SERVER['HTTP_AUTHORIZATION']`,
matched with `/^Bearer\s+(.+)$/i`), verifies the JWT, and re-loads the user to confirm they
exist and are `active`. On success it returns `data` containing `sub` (the user id), `email`,
`role`, and a sanitised `user` object. The full JWT mechanics live in
[Chapter 13](13-chapter-authentication-and-authorization.md).

Three roles exist: **`user`** (customer), **`engineer`**, and **`admin`**. Role gating happens
at two levels:

- **Endpoint-level gate.** `jobs.php` rejects anyone who is not `engineer` or `admin` with a
  `403` immediately after auth (`jobs.php:43`). `auth.php` and `orders.php` have no blanket role
  gate (orders is "any authenticated user"); `dashboard.php` is "any authenticated user" but
  scopes results by role.
- **Per-task gate.** Individual cases add finer checks — e.g. `orders.php` `set_status` is
  admin-only (`orders.php:134`), `dashboard.php` `leaderboard` is admin-only
  (`dashboard.php:75`), and several order tasks branch on `role` to widen access (admins/
  engineers may view any order; customers only their own — `orders.php:80`).

> **Note:** `auth.php` is the one endpoint where most tasks are **public** — they must be, since
> a user has no token before logging in. `verify_token` is the exception: it exists precisely to
> validate an existing token (`auth.php:113`).

---

## 6. The request lifecycle

The sequence below traces a representative authenticated call — listing an engineer's jobs —
from the client through to the JSON envelope.

```mermaid
sequenceDiagram
    participant C as Client (src/lib/api.ts)
    participant E as jobs.php (?task=mine)
    participant U as User (verifyUser)
    participant S as Order (service class)
    participant DB as PDOClass → MySQL
    participant O as Output

    C->>E: POST /jobs.php?task=mine + Bearer token
    Note over E: require init.php<br/>read $jsonInput, $task
    E->>U: $USCl->verifyUser()
    U->>DB: SELECT user by JWT sub
    DB-->>U: user row (active?)
    U-->>E: { success, data:{ sub, role } }
    Note over E: role gate: engineer|admin else 403
    E->>S: $ORDCl->getMyJobs($engineerId)
    S->>DB: query($sql, $params)
    DB-->>S: rows
    S-->>E: { success:true, data:{...} }
    E->>O: Output::json($resp)
    O-->>C: HTTP 200 + JSON
```

Key facts visible in this flow:
- The body is parsed **once** in `init.php` and read as `$jsonInput` (`init.php:9`).
- Auth and role checks run **before** any business call (`jobs.php:34`, `:43`).
- The service class touches the DB via the shared `PDOClass` singleton (§3).
- `Output::json`/`success`/`error` is always the final statement — it `exit`s the script
  (`Output.class.php:34`, `:62`).

---

## 7. Endpoint reference — Auth (`auth.php`)

Base path: `/api/v1/auth.php?task=<task>`. All inputs are read from the JSON request body.
Most tasks are **public** (no token); `verify_token` reads the bearer token from the header.

| Task | Method | Auth? | Key inputs (body) | Purpose | Access |
|------|--------|-------|-------------------|---------|--------|
| `signup` | POST | No | `email*`, `password*`, `firstname`, `lastname`, `role` (default `user`) | Register a user; returns `201` on success, `400` otherwise | Public |
| `login` | POST | No | `email*`, `password*` | Authenticate; returns a JWT on success (`200`) or `401` | Public |
| `google_login` | POST | No | `id_token*` | Sign in / sign up via a Google ID token | Public |
| `forgot_password` | POST | No | `email*` | Begin password reset; **always returns `200`** (vague by design, to avoid leaking which emails exist) | Public |
| `reset_password` | POST | No | `email*`, `token*`, `password*` | Complete a password reset with the emailed token | Public |
| `verify_token` | POST | Bearer | — (reads `Authorization` header) | Validate the current token; "who am I" / session check | Any logged-in user |

Notes verified against code:
- Required-field validation returns `422` (e.g. missing email/password, `auth.php:36`).
- Each task delegates to a `User` method — `signup`/`login`/`googleLogin`/`requestPasswordReset`/
  `resetPassword`/`verifyUser` (`auth.php:40`, `:61`, `:74`, `:87`, `:102`, `:114`).
- Unknown or missing `task` returns `404` (`auth.php:120`).

> **Note:** The client wraps `login`, `signup`, and `forgot_password` as `public: true` requests
> in `src/lib/api.ts:388` — i.e. it does not attach a bearer token for these.

---

## 8. Endpoint reference — Orders (`orders.php`)

Base path: `/api/v1/orders.php?task=<task>`. `stages` is public; every other task requires a
valid bearer token (any role), enforced at `orders.php:35`. Customers act only on their own
orders; admins/engineers get widened access on read tasks, and admins alone can override status.

| Task | Method | Auth? | Key inputs | Purpose | Access |
|------|--------|-------|-----------|---------|--------|
| `stages` | GET | No | — | Return the full ordered stage list | Public |
| `create` | POST | Bearer | `vehicle*`, `upfit_type*`, `name*`, `unit`, `agency`, `subcategory` (`basic`/`premium`/`elite`), `cost`, `upfitter_config` | Create an order (status starts at `quote`); seeds components & syncs Odoo. `201` on success | Any logged-in user (owns the order) |
| `list` | POST | Bearer | `user_id` (admin/engineer only) | List the caller's orders; admins/engineers may pass `user_id` to list another user's | Owner; admin/engineer for others |
| `detail` | POST/GET | Bearer | `id*` (body or query) | Full order detail | Owner only; admin/engineer for any order |
| `update_config` | POST | Bearer | `id*`, `config_json*` | Replace the saved 3D upfitter configuration | Owner only; admin for any order |
| `cancel` | POST | Bearer | `id*` | Cancel the caller's order | Owner only |
| `set_status` | POST | Bearer | `id*`, `status*` (`quote`/`in_progress`/`awaiting_parts`/`completed`/`cancelled`) | Manual status override; syncs Odoo | **Admin only** |

Code-verified details and access mechanics:
- **`create`** validates `vehicle` + `upfit_type` at the endpoint (`orders.php:48`), but the
  `Order::createOrder` service *also* requires `name` and returns an error if it is missing
  (`builder-backend/libs/Order.class.php:58`). Treat `name` as required.
- **`detail`** passes an `ownerCheck` of `0` for admin/engineer (no ownership filter) or the
  caller's id for customers (`orders.php:80`); a missing order returns `404` (`orders.php:84`).
- **`update_config`** reads `config_json` (not `upfitter_config`) and, for admins, bypasses the
  ownership check by fetching the order's `user_id` directly (`orders.php:92`).
- **`set_status`** is gated `if ($role !== 'admin')` → `403` (`orders.php:134`); valid statuses
  are enforced again in the service (`Order.class.php:710`).
- Service tasks return a `code` on failure that the endpoint forwards as the HTTP status
  (`$resp['code'] ?? 400`, e.g. `orders.php:128`).

> **Warning — docblock drift.** The header comment in `orders.php:5` lists `update_config` taking
> `upfitter_config` and omits `set_status` entirely. The **code is canonical**: the parameter is
> `config_json` (`orders.php:94`) and `set_status` is a real admin task (`orders.php:133`). Logged
> in Chapter 16.

---

## 9. Endpoint reference — Jobs (`jobs.php`)

Base path: `/api/v1/jobs.php?task=<task>`. Every task requires a valid bearer token **and** a
role of `engineer` or `admin` — both enforced up front (`jobs.php:34`, `:43`). All jobs are the
engineer-facing view of the same underlying orders, served by the `Order` service class.

| Task | Method | Auth? | Key inputs | Purpose | Access |
|------|--------|-------|-----------|---------|--------|
| `available` | POST | Bearer | — | List unclaimed jobs | Engineer/admin |
| `mine` | POST | Bearer | — | List jobs assigned to the caller | Engineer/admin |
| `detail` | POST/GET | Bearer | `id*` (body or query) | Full job detail (no ownership filter) | Engineer/admin |
| `claim` | POST | Bearer | `id*` | Claim an available job as primary engineer | Engineer/admin |
| `assign_engineer` | POST | Bearer | `id*`, `engineer_id*` | Assign a collaborator engineer to a job | Engineer/admin (role passed to service for rule checks) |
| `submit_update` | POST | Bearer | `id*`, `stage_id`, `progress`, `note`, `flagged`, `components[]` | Append a progress-update log entry | Engineer/admin |
| `upload_photos` | POST | Bearer | `id*`, `update_id`, **either** `photos[{data,caption,stage_label}]` (base64 JSON) **or** multipart `$_FILES['photos']` | Attach photos to a job/update via S3 | Engineer/admin |
| `start_timer` | POST | Bearer | `id*` | Start the work timer for the job | Engineer/admin |
| `stop_timer` | POST | Bearer | `id*` | Stop the work timer and accrue elapsed time | Engineer/admin |
| `set_est_hours` | POST | Bearer | `id*`, `hours*` (positive) | Set the estimated completion hours | Engineer/admin |

Code-verified details:
- **`submit_update`** accepts either `stage_id` or `stageId` for the stage, defaulting other
  fields (`progress` 0, `note` '', `flagged` false, `components` []) (`jobs.php:116`).
- **`upload_photos`** supports two transports: a JSON array of base64 images (Path A,
  `jobs.php:141`) or a multipart `$_FILES['photos']` upload that is normalised, filtered to
  `image/*`, and passed as local temp paths to `S3Bucket` (Path B, `jobs.php:154`). If neither
  yields a photo it returns `422` (`jobs.php:186`). S3 details are in
  [Chapter 14](14-chapter-integrations.md).
- **`set_est_hours`** requires a strictly positive `hours` (`jobs.php:226`).
- Each task delegates to the matching `Order` method — `getAvailableJobs`, `getMyJobs`,
  `getOrderById`, `claimJob`, `assignEngineer`, `submitUpdate`, `uploadPhotos`, `startTimer`,
  `stopTimer`, `setEstimatedHours` — whose logic (claim rules, timer math, auto-completion) is
  documented in [Chapter 11](11-chapter-order-and-job-lifecycle-technical.md).

---

## 10. Endpoint reference — Dashboard (`dashboard.php`)

Base path: `/api/v1/dashboard.php?task=<task>`. Every task requires a valid bearer token
(`dashboard.php:30`); results are **scoped by role** inside the `Dashboard` service. `limit` and
`months` are read from the JSON body or the query string (`dashboard.php:39`).

| Task | Method | Auth? | Key inputs | Purpose | Access |
|------|--------|-------|-----------|---------|--------|
| `summary` | POST | Bearer | — | Role-aware stat cards | Any logged-in user (role-scoped) |
| `activity` | POST | Bearer | `limit` (default 20) | Recent activity feed | Any logged-in user (role-scoped) |
| `orders_snapshot` | POST | Bearer | `limit` (default 5) | Snapshot of active orders/jobs | Any logged-in user (role-scoped) |
| `chart_data` | POST | Bearer | `months` (default 6) | Monthly time-series data for charts | Any logged-in user (role-scoped) |
| `leaderboard` | POST | Bearer | `limit` (default 10) | Engineer leaderboard | **Admin only** |

Code-verified details:
- Defaults are applied with the `?:` idiom — e.g. `getActivity($userId, $role, $limit ?: 20)`
  (`dashboard.php:54`). The documented caps (activity 50, snapshot 20, chart 24, leaderboard 50)
  are enforced inside `Dashboard.class.php`, not the endpoint.
- **`leaderboard`** is gated `if ($role !== 'admin')` → `403` (`dashboard.php:75`).
- Each task delegates to `Dashboard` methods `getSummary`, `getActivity`, `getOrdersSnapshot`,
  `getChartData`, `getLeaderboard`. The functional/business view of these widgets is in
  [Chapter 04](04-chapter-tracking-engineer-and-dashboards.md).

> **Note:** The dashboard auth-failure response uses a custom shape
> (`{ success:false, auth:false, message }`) rather than passing `$auth` through verbatim
> (`dashboard.php:31`) — a minor inconsistency with `orders.php`/`jobs.php`, which forward
> `$auth` directly.

---

## 11. Runbook — Add a new endpoint task

> **Runbook:** Add a new operation to an existing endpoint file, with auth, a role check, a
> service call, and a proper response. (Adding a *new* endpoint file follows the same shape —
> copy the bootstrap + auth-guard preamble from an existing file.)

Use `orders.php` as the model. To add, say, a `clone` task that duplicates an order:

1. **Implement the logic in the service class, not the endpoint.** Add a method to
   `builder-backend/libs/Order.class.php` (e.g. `public function cloneOrder(int $orderId, int $userId): array`)
   that does all SQL via `$this->db` and returns an array shaped like the others —
   `['success' => bool, 'message' => string, 'data' => [...], 'code' => int]` on failure (mirror
   the `err()` helper at `Order.class.php:980`). Keep the wire layer dumb.

2. **Add a `case` to the switch** in the endpoint file, before the `default`:
   ```php
   case 'clone':
       $id = (int) ($jsonInput['id'] ?? 0);
       if (!$id) {
           Output::error('id is required', [], 422);   // validate inputs → 422
       }
       // role check if needed (see step 3)
       $resp = $ORDCl->cloneOrder($id, $userId);        // call the service
       Output::json($resp, $resp['success'] ? 201 : ($resp['code'] ?? 400));
       break;
   ```
   Read inputs from `$jsonInput` (the body parsed in `init.php:9`); for read-style tasks also
   accept `$_GET` as `detail` does (`orders.php:73`).

3. **Add a role check** if the task is privileged — match the existing idiom:
   ```php
   if ($role !== 'admin') {
       Output::json(['success' => false, 'message' => 'Admins only'], 403);
   }
   ```
   The blanket auth guard (`verifyUser()` at `orders.php:35`) already runs for every non-public
   task, so `$userId` and `$role` are in scope. Public tasks (like `stages`) must be handled
   *before* the auth guard — see `orders.php:30`.

4. **Always exit through `Output`.** Use `Output::error($msg, [], $code)` for validation
   failures (it wraps the envelope and `exit`s) and `Output::json($resp, $httpCode)` to forward
   a service-array result. Forward the service's own failure code with `$resp['code'] ?? 400`
   so HTTP status matches the business outcome.

5. **Document and verify.** Update the file's header docblock table to match (it is the only
   in-repo spec, and as §8 shows it can drift). Then exercise the task end to end with the bearer
   token of an appropriate role and confirm both the success path and the `422`/`403`/`404`
   branches. If the client will call it, add a wrapper in `src/lib/api.ts` following the existing
   `apiRequest("/orders.php?task=…")` pattern (`src/lib/api.ts:160`).

---

## See also
**Why this exists →** [Chapter 02 — Business Logic & Workflow Flows](02-chapter-business-logic-and-workflow-flows.md) — the business rules these endpoints implement; and [Chapter 04 — Tracking, Engineer & Dashboards](04-chapter-tracking-engineer-and-dashboards.md) — how the dashboard/job data is used day-to-day.

- [Chapter 11 — Order & Job Lifecycle (Technical)](11-chapter-order-and-job-lifecycle-technical.md) — the `Order` service methods these endpoints call.
- [Chapter 12 — Data Model & Database](12-chapter-data-model-and-database.md) — the tables behind the queries.
- [Chapter 13 — Authentication & Authorization](13-chapter-authentication-and-authorization.md) — JWT issuance/validation and `verifyUser` internals.
- [Chapter 14 — Integrations](14-chapter-integrations.md) — S3 photo upload and Odoo sync triggered by these tasks.
- [Chapter 16 — Roadmap, Known Gaps & Glossary](16-chapter-roadmap-known-gaps-and-glossary.md) — open CORS, error-swallowing in `PDOClass`, response-shape inconsistency, and the `orders.php` docblock drift noted here.
