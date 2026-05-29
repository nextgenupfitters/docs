# Chapter 15 — Deployment & Operations

> This chapter is the operational reference for the NextGen Upfitters platform: how to set up
> a local development environment, how the two applications are built and run, how environments
> and configuration are switched, and how to deploy and smoke-test production.

**Audience:** Engineers and ops/devops staff who build, run, deploy, or operate the platform.
**Prerequisites:** [Chapter 05 — System Architecture](05-chapter-system-architecture.md) for the
big picture. Cross-references [Chapter 12 — Data Model & Database](12-chapter-data-model-and-database.md)
(schema), [Chapter 13 — Authentication & Authorization](13-chapter-authentication-and-authorization.md)
(JWT/secrets), and [Chapter 14 — Integrations](14-chapter-integrations.md) (S3, Odoo, Google).
**In this chapter:**
- The deployment topology at a glance
- Local development setup (frontend + backend)
- Environments, ports, and the `ENV=DEV|PROD` switch
- The full configuration reference for both applications
- Production concerns: serving, static assets, CORS, logs
- Runbooks: run locally, deploy frontend, deploy backend, production smoke test

---

## 1. Deployment topology

The platform is two independently deployable applications plus a database and three external
services. The frontend is a Next.js 16 app; the backend is a vanilla-PHP REST API talking to
MySQL over PDO. The browser loads the frontend, and both the browser and the Next.js server
reach the PHP API at a base path of `/api/v1/`.

```mermaid
flowchart LR
    Browser["Browser<br/>(SPA + 3D builder)"]
    subgraph FE["Frontend host"]
        Next["Next.js 16 server<br/>next start (port 3003)"]
        Assets["public/assets/<br/>GLB · HDRI · configs · thumbnails"]
    end
    subgraph BE["Backend host"]
        PHP["PHP API<br/>/api/v1/*.php (?task=)"]
    end
    DB[("MySQL<br/>nextgenupfitters")]
    S3["AWS S3<br/>(RFP / photo uploads)"]
    Odoo["Odoo CRM<br/>(XML-RPC)"]
    Google["Google OAuth<br/>(token verify)"]

    Browser -->|HTTPS| Next
    Browser -->|"GLB / HDRI / images"| Assets
    Browser -->|"fetch NEXT_PUBLIC_API_BASE"| PHP
    Next -->|server-side fetch| PHP
    PHP -->|PDO| DB
    PHP -->|S3 SDK| S3
    PHP -->|XML-RPC| Odoo
    PHP -->|HTTPS verify| Google
```

> **Note:** The frontend and backend share no runtime process and no filesystem. The only
> contract between them is HTTP at `NEXT_PUBLIC_API_BASE`. The default
> `http://localhost/api/v1/` (`src/lib/api.ts:11`, frontend `.env:1`) assumes the PHP API is
> served at the web root on port 80. In production these are typically two hosts (or two
> origins behind one reverse proxy), which is why CORS is configured wide open (§5.3).

---

## 2. Environments & ports

The two apps run on distinct ports and switch behavior on a single environment flag each.

| Environment | App | Command | Port | Notes |
|-------------|-----|---------|------|-------|
| Local dev | Frontend | `npm run dev` | 3000 | Next.js dev server with HMR (`package.json:6`) |
| Local prod-preview | Frontend | `npm run build` then `npm run start` | 3003 | `next start -p 3003` (`package.json:8`) |
| Local dev | Backend | PHP built-in server or local web server | 80 (default base) | Served so `/api/v1/` resolves; matches the frontend default base |
| Production | Frontend | `next start` (or a Node host / static export behind a proxy) | 3003 (configurable) | See §5.1 |
| Production | Backend | PHP-FPM behind Nginx/Apache | 443 | `ENV=PROD` (§3) |

> **Note:** `npm run dev` runs on Next.js's default port 3000; `npm run start` is explicitly
> pinned to 3003 (`package.json:8`). They differ on purpose, so a prod-preview can run
> alongside the dev server. The frontend's `APP_WEBSITE` equivalent on the backend
> (`APP_WEBSITE=https://localhost:3000`, backend `.env:24`) points reset links at the dev port.

---

## 3. The `ENV=DEV|PROD` switch (backend)

The backend reads a single `ENV` variable to decide how loudly it reports errors and whether it
leaks development conveniences. It is read with `getenv('ENV')` and compared against the literal
`'PROD'`.

In `init.php` the flag toggles PHP error display (`builder-backend/init.php:43`):

```php
if (getenv('ENV') === 'PROD') {
    // PROD — hide errors
    ini_set('display_errors', 0);
    ini_set('display_startup_errors', 0);
    ini_set('log_errors', 1);
    error_reporting(E_ALL & ~E_DEPRECATED & ~E_STRICT);
} else {
    // DEV — show errors
    ini_set('display_errors', 1);
    ...
}
```

The same flag governs a sharper behavior in password reset. In any non-`PROD` environment, the
raw reset token is returned in the API response so it can be tested without a working mailer
(`builder-backend/libs/User.class.php:277`):

```php
// In DEV only — expose the raw token so you can test without email
$extra = (getenv('ENV') !== 'PROD') ? ['dev_token' => $token] : [];
```

> **Warning:** `ENV` must be set to exactly `PROD` in production. Any other value (including
> unset, lowercase `prod`, or `DEV`) leaves PHP errors visible to clients **and** exposes the
> `dev_token` in the password-reset response, which would let anyone reset any account's
> password. See [Chapter 13](13-chapter-authentication-and-authorization.md) for the reset
> flow. There is a related casing inconsistency in the frontend `.env` (`env=DEV`, lowercase
> key — frontend `.env:2`) that has no effect on Next.js; logged for
> [Chapter 16](16-chapter-roadmap-known-gaps-and-glossary.md).

> **Note — where the backend reads its env file.** `init.php` loads variables with phpdotenv,
> preferring a sibling `not_accessible/` directory two levels above the app root and falling
> back to the app directory itself (`builder-backend/init.php:13`). In production, place the
> populated `.env` in that out-of-webroot `not_accessible/` folder so secrets are never served
> as a static file.

---

## 4. Configuration reference (both apps)

Values are intentionally omitted — only variable **names** and their purpose are listed. Never
commit real secret values; see [Chapter 13](13-chapter-authentication-and-authorization.md) and
[Chapter 14](14-chapter-integrations.md) for rotation guidance.

### 4.1 Frontend (`.env`)

| Variable | Purpose | Source |
|----------|---------|--------|
| `NEXT_PUBLIC_API_BASE` | Base URL of the PHP API (default `http://localhost/api/v1/`). Trailing slash is stripped. Must be `NEXT_PUBLIC_`-prefixed to reach the browser bundle. | `src/lib/api.ts:11`, frontend `.env:1` |

> **Note:** The frontend has exactly one operational variable. There is also a stray
> lowercase `env=DEV` line in the frontend `.env` (frontend `.env:2`) that Next.js ignores —
> it is not read anywhere in `src/`.

### 4.2 Backend (`.env`, loaded via phpdotenv)

| Variable | Purpose | Source |
|----------|---------|--------|
| `ENV` | `DEV` or `PROD`; controls error display and the `dev_token` leak (§3). | `builder-backend/init.php:43`, `libs/User.class.php:277` |
| `DB_HOST` | MySQL host. | `init.php:19`, `libs/PDOClass.class.php:10` |
| `DB_USER` | MySQL username. | `init.php:20` |
| `DB_PASS` | MySQL password. | `init.php:21` |
| `DB_DATABASE` | MySQL schema name (e.g. `nextgenupfitters`). | `init.php:22` |
| `JWT_SECRET` | HS256 signing secret for JWTs (falls back to `change_me_in_env` if unset). | `libs/User.class.php:33` |
| `APP_WEBSITE` | Base URL used to build password-reset links. | `libs/User.class.php:498` |
| `GOOGLE_CLIENT_ID` | Google OAuth client ID for verifying `id_token` on Google login. | `libs/User.class.php:468` |
| `ODOO_URL` | Odoo CRM base URL for XML-RPC sync. | `libs/Odoo.class.php:67`, `libs/OdooMig.class.php:62` |
| `ODOO_DB` | Odoo database name. | `libs/Odoo.class.php:68`, `libs/OdooMig.class.php:63` |
| `ODOO_USERNAME` | Odoo login. | `libs/Odoo.class.php:69`, `libs/OdooMig.class.php:64` |
| `ODOO_PASSWORD` | Odoo password / API key. | `libs/Odoo.class.php:70`, `libs/OdooMig.class.php:65` |
| `ODOO_STAGE_NEW_QUOTE` | CRM pipeline stage ID for new quotes (defaults to 1). | `libs/OdooMig.class.php:73` |
| `ODOO_STAGE_DESIGN` | CRM stage ID for design (default 8). | `libs/OdooMig.class.php:74` |
| `ODOO_STAGE_IN_PROGRESS` | CRM stage ID for in-progress (default 2). | `libs/OdooMig.class.php:75` |
| `ODOO_STAGE_AWAITING` | CRM stage ID for awaiting (default 3). | `libs/OdooMig.class.php:76` |
| `ODOO_STAGE_WON` | CRM stage ID for won (default 4). | `libs/OdooMig.class.php:77` |
| `BUCKET` | Default S3 bucket name for uploads. | `libs/S3Bucket.php:19` |
| `BUCKET_REGION` | AWS region for the S3 bucket. | `libs/S3Bucket.php:42` |
| `BUCKET_ID` | AWS access key ID (S3). | `libs/S3Bucket.php:44` |
| `BUCKET_IK` | AWS secret access key (S3). | `libs/S3Bucket.php:43` |
| `B2_BUCKET_REGION` / `B2_BUCKET_IK` / `B2_BUCKET_ID` | Alternate Backblaze B2 credentials, used only when the bucket provider is `b2`. | `libs/S3Bucket.php:25` |

> **Warning:** The repository `.env` (backend `.env`) currently contains **real-looking
> credentials** committed to source control — DB password, JWT secret, Odoo password, AWS S3
> key/secret, and several third-party API keys. Treat all of them as compromised: rotate before
> any production use and remove the file from version control. The `.gitignore` should exclude
> `.env`. Rotation procedures are in [Chapter 14](14-chapter-integrations.md). Logged for
> [Chapter 16](16-chapter-roadmap-known-gaps-and-glossary.md).

> **Note:** Several keys in the committed backend `.env` (`SAMGOV_API_KEY`, `OPENROUTER_API_KEY`,
> `XAI_API_KEY`, `xapi`, `or`) are **not** referenced anywhere under `libs/` or `api/`. They
> appear to be leftovers and are documented here only so operators do not assume they are load-
> bearing. See Chapter 16.

---

## 5. Production concerns

### 5.1 Serving the Next.js build

The frontend is a standard Next.js 16 App Router application. Build with `npm run build`
(`package.json:7`) and serve the output with `npm run start`, which runs `next start -p 3003`
(`package.json:8`). Run the build behind a reverse proxy that terminates TLS and forwards to
port 3003. `NEXT_PUBLIC_API_BASE` is baked into the client bundle **at build time** because it
is a `NEXT_PUBLIC_` variable — changing the API base requires a rebuild, not just a restart.

### 5.2 Serving the PHP API under `/api/v1/`

Each endpoint file is a standalone entry point that `require`s `init.php` and dispatches on a
`?task=` query parameter — for example `/api/v1/auth.php?task=login`
(`builder-backend/api/v1/auth.php:14`). Configure the web server so requests to `/api/v1/`
resolve to `builder-backend/api/v1/`. The four public entry files are `auth.php`, `orders.php`,
`jobs.php`, and `dashboard.php`; `index.php` in that directory is a placeholder
(`builder-backend/api/v1/index.php` contains only `ll`). Run PHP via PHP-FPM behind Nginx or
Apache with the populated `.env` placed in the out-of-webroot `not_accessible/` directory (§3).

> **Warning — no migrations.** The schema is not version-controlled; there are no migration
> files. The database named by `DB_DATABASE` (default `nextgenupfitters`) must already exist
> with the correct tables, or the first PDO connection will fail and the app will `die()` with
> "Database Connection Failed" (`libs/PDOClass.class.php:33`). Use the
> [Chapter 12 — "Recreate the schema from scratch" runbook](12-chapter-data-model-and-database.md)
> to provision the database before first run.

### 5.3 CORS

`init.php` sends permissive CORS headers on every request and short-circuits pre-flight
`OPTIONS` requests with a 200 (`builder-backend/init.php:62`):

```php
header("Access-Control-Allow-Origin: *");
header("Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS");
header("Access-Control-Allow-Headers: Content-Type, Authorization");
header("Access-Control-Allow-Credentials: true");
```

> **Warning:** `Access-Control-Allow-Origin: *` combined with
> `Access-Control-Allow-Credentials: true` is rejected by browsers for credentialed requests
> and is permissive by design. For production, replace `*` with the exact frontend origin
> (the inline comment in `init.php` notes this). See Chapter 16.

### 5.4 Static assets

All 3D and UI assets are served by the frontend from `public/assets/` — `cars/` (vehicle GLBs),
`backgrounds/` (environment GLBs), `weather/` (HDRI maps), `configs/` (vehicle/light JSON), and
`thumbnails/` (preview images). These are large binary files; serve them with a CDN or
long-lived cache headers in production. They are loaded at runtime over `fetch`/loader URLs
(see [Chapter 06](06-chapter-3d-builder-engine.md) and
[Chapter 08](08-chapter-assets-and-configuration.md)), not through the PHP API. S3 holds a
separate class of assets — user-uploaded RFP documents and engineer photos — described in
[Chapter 14](14-chapter-integrations.md).

### 5.5 Logs

The backend writes to PHP's error log (`log_errors` is enabled in both DEV and PROD —
`init.php:47`, `:52`). Application-level diagnostics use `error_log()` in order and CRM-sync
paths (`libs/Order.class.php`, `libs/OdooMig.class.php`). There is no structured log file or
log rotation built into the app — logs land wherever the PHP `error_log` directive points
(typically the FPM/web-server error log). Configure `error_log` and rotation at the PHP/web-
server level. The frontend has no server-side logging beyond Next.js defaults.

---

## 6. Runbooks

### 6.1 Runbook — Run locally (both repos)

> **Runbook:** Bring up the full stack on a developer machine.

1. **Prerequisites.** Node.js (with `npm`) for the frontend; PHP 8.x with the `pdo`/`pdo_mysql`
   extensions and Composer for the backend; a running MySQL server.
2. **Provision the database.** Create the schema named by `DB_DATABASE` (default
   `nextgenupfitters`) and create its tables using the
   [Chapter 12 schema runbook](12-chapter-data-model-and-database.md) — there are no migration
   files to run.
3. **Configure the backend.** Populate `builder-backend/.env` with the variables in §4.2 (at
   minimum `ENV=DEV`, `DB_HOST`, `DB_USER`, `DB_PASS`, `DB_DATABASE`, `JWT_SECRET`,
   `APP_WEBSITE`). Then install PHP dependencies:
   ```bash
   composer install
   ```
4. **Serve the backend** so that `/api/v1/` resolves at `http://localhost/`. For example, point
   a local Apache/Nginx vhost at `builder-backend/`, or use PHP's built-in server from the repo
   root. The frontend's default `NEXT_PUBLIC_API_BASE` expects the API on port 80.
5. **Configure & run the frontend.** Ensure `frontend .env` has
   `NEXT_PUBLIC_API_BASE=http://localhost/api/v1/` (the committed default), then:
   ```bash
   npm install
   npm run dev
   ```
6. **Open the app.** Visit `http://localhost:3000`. Sign up or log in (`/auth`), then open the
   builder at `/dashboard/builder`.
7. **Verify the connection.** A successful login means the frontend reached the PHP API and the
   DB. If catalog data loads but orders fail, check `NEXT_PUBLIC_API_BASE`, CORS, and the DB
   connection. With `ENV=DEV`, PHP errors surface directly in API responses, which speeds
   diagnosis (§3).

> **Note:** `npm run lint` (`package.json:9`) runs ESLint and is the only quality gate
> configured — there is no test framework in either repo. See Chapter 16.

### 6.2 Runbook — Deploy the frontend

> **Runbook:** Ship a production frontend build.

1. **Set the API base.** Confirm `NEXT_PUBLIC_API_BASE` points at the production API origin
   (e.g. `https://api.example.com/api/v1/`). Because it is inlined at build time, this must be
   correct **before** building.
2. **Build.** Run `npm ci` (or `npm install`) then `npm run build` (`package.json:7`).
3. **Start.** Run `npm run start` to serve on port 3003 (`package.json:8`), or run it under a
   process manager. Place a reverse proxy in front to terminate TLS and forward to 3003.
4. **Static assets.** Ensure `public/assets/` is deployed alongside the build and, ideally,
   fronted by a CDN with long cache lifetimes (§5.4).
5. **Verify.** Load the site over HTTPS; confirm the 3D builder renders (assets load) and login
   succeeds (API reachable). If the API base is wrong, the browser console shows failed
   requests to the old origin — rebuild after fixing.

### 6.3 Runbook — Deploy the backend

> **Runbook:** Deploy the PHP API to a production host.

1. **Install dependencies.** Run `composer install --no-dev --optimize-autoloader` on the host
   (the app requires `firebase/php-jwt`, `vlucas/phpdotenv`, `aws/aws-sdk-php`, and `ext-pdo`
   per `builder-backend/composer.json`).
2. **Place secrets out of webroot.** Put the populated `.env` in the `not_accessible/` directory
   two levels above the app root so `init.php` loads it from there (`init.php:13`) and the web
   server never serves it.
3. **Set `ENV=PROD`.** This suppresses error display and disables the `dev_token` leak (§3).
4. **Provision the database.** Confirm `DB_DATABASE` exists with the full schema (Chapter 12)
   and that `DB_HOST`/`DB_USER`/`DB_PASS` reach it.
5. **Configure the web server.** Route `/api/v1/*.php` to `builder-backend/api/v1/` under
   PHP-FPM. Restrict CORS to the real frontend origin (§5.3).
6. **Configure logging.** Set the PHP `error_log` target and rotation (§5.5).
7. **Verify.** Run the smoke test (§6.4).

### 6.4 Runbook — Production smoke test

> **Runbook:** Confirm a fresh deployment is healthy end to end.

1. **API reachability.** `POST` to `/api/v1/auth.php?task=login` with valid credentials and
   confirm a `200` with a JWT in the response (`api/v1/auth.php:14`,
   [Chapter 13](13-chapter-authentication-and-authorization.md)).
2. **`ENV=PROD` confirmed.** Trigger a `forgot_password` request and confirm the response does
   **not** contain a `dev_token` field, and that a deliberately bad request returns no PHP stack
   trace (§3). If either leaks, `ENV` is misconfigured.
3. **Database.** Log in and load the orders list (`/api/v1/orders.php`); a non-error response
   confirms the DB connection and schema.
4. **Frontend.** Load the site over HTTPS, confirm the 3D builder renders a vehicle (assets and
   `public/assets/configs/*.json` load) and that login from the UI succeeds.
5. **Integrations (spot-check).** Create an order and confirm the Odoo lead appears (or the sync
   is logged), and upload a photo/RFP and confirm it lands in S3
   ([Chapter 14](14-chapter-integrations.md)). These are fire-and-forget; check logs (§5.5) if
   they appear to do nothing.
6. **CORS.** From the production frontend origin, confirm browser requests to the API succeed
   (no CORS console errors).

---

## See also
**Why this exists →** [Chapter 05 — System Architecture](05-chapter-system-architecture.md) — the
whole-system picture this chapter operationalizes.

- [Chapter 12 — Data Model & Database](12-chapter-data-model-and-database.md) — the schema-recreation runbook referenced for first-run provisioning.
- [Chapter 13 — Authentication & Authorization](13-chapter-authentication-and-authorization.md) — JWT secret, the password-reset flow, and the `dev_token` behavior.
- [Chapter 14 — Integrations](14-chapter-integrations.md) — S3, Odoo, and Google config and credential rotation.
- [Chapter 16 — Roadmap, Known Gaps & Glossary](16-chapter-roadmap-known-gaps-and-glossary.md) — committed secrets, wide-open CORS, no migrations, no tests.
