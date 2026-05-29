# Chapter 12 — Data Model & Database

> This chapter reconstructs the MySQL data model from the SQL embedded in the backend classes
> — there is no schema file or migration set in the repository. It documents every table, its
> columns (with inferred types), the relationships between them, and the enumerated value sets
> that drive the order/job lifecycle.

**Audience:** Engineers and DBAs who need to understand, query, recreate, or extend the
database.
**Prerequisites:** [Chapter 09 — Backend Architecture & API Reference](09-chapter-backend-architecture-and-api-reference.md)
for how queries are issued; [Chapter 11 — Order & Job Lifecycle (Technical)](11-chapter-order-and-job-lifecycle-technical.md)
for the code paths that write these tables. For the business meaning of the lifecycle, read
[Chapter 02 — Business Logic & Workflow Flows](02-chapter-business-logic-and-workflow-flows.md).
**In this chapter:**
- How this model was reconstructed, and the critical caveat about missing migrations
- The entity-relationship diagram for the whole schema
- A column-by-column reference for every table
- The enumerated value sets (order status, component status, user role/status, sync status)
- The Odoo integration tables (`odoo_sync_log`, `odoo_sync_errors`, `opportunities_qualified`)
- A runbook for recreating the schema from scratch

---

## 1. How this model was reconstructed (and a hard caveat)

> **Warning — there are no migrations or schema files.** The repository contains **no**
> `CREATE TABLE` statements, no migration directory, and no SQL dump. Every table, column,
> type, and constraint documented here is **inferred from the `INSERT`/`UPDATE`/`SELECT`
> statements** in `builder-backend/libs/Order.class.php`, `User.class.php`,
> `Dashboard.class.php`, and `Odoo.class.php`. The live MySQL schema is therefore the *only*
> authoritative source for exact column types, lengths, defaults, indexes, and foreign-key
> constraints. This is a significant operational gap and is recorded for
> [Chapter 16](16-chapter-roadmap-known-gaps-and-glossary.md).

Because of that, every type below is marked as **inferred**. The inference rules used:

- A column compared against a fixed string set in PHP (e.g. `in_array($status, [...])`) is
  documented as an **ENUM-like** column; whether it is a true MySQL `ENUM` or a `VARCHAR` with
  application-level validation **cannot be determined from code** — both behave identically to
  the queries. Treat the value sets as canonical, the storage type as inferred.
- A column written with `password_hash(...)` is a hash string → `VARCHAR(255)`.
- A column written with `NOW()` is a `DATETIME`/`TIMESTAMP`.
- A column read/written as `(int)`/`(float)` is an integer / decimal.
- A column holding `json_encode(...)` output is documented as `JSON` (or `LONGTEXT`; both work).

Where a constraint (PK, FK, NOT NULL, default) is implied by usage rather than declared, the
notes say so explicitly.

---

## 2. Entity-relationship diagram

The core platform schema centres on `orders`. `users` plays three roles (customer, primary
engineer, collaborator). `stages` is a lookup table for the build pipeline. The Odoo tables
(bottom group) belong to a **separate** lead-sync subsystem and are only loosely coupled to
the platform via `odoo_lead_id`.

```mermaid
erDiagram
    users ||--o{ orders : "places (user_id)"
    users ||--o{ orders : "leads (primary_engineer_id)"
    users ||--o{ order_engineers : "assigned via"
    users ||--o{ order_updates : "authors"
    users ||--o{ order_photos : "uploads"
    users ||--o{ password_resets : "by email"
    stages ||--o{ orders : "current stage"
    stages ||--o{ order_updates : "logged at"
    orders ||--o{ order_components : "contains"
    orders ||--o{ order_engineers : "staffed by"
    orders ||--o{ order_updates : "has log"
    orders ||--o{ order_photos : "has photos"
    order_updates ||--o{ order_photos : "attaches"

    odoo_sync_log ||--o{ odoo_sync_errors : "records failures"
    opportunities_qualified ||--o{ odoo_sync_errors : "errored on"

    users {
        int id PK
        varchar email UK
        varchar password_hash
        enum role
        enum status
    }
    orders {
        int id PK
        varchar order_ref UK
        varchar job_ref UK
        int user_id FK
        int primary_engineer_id FK
        int stage_id FK
        enum status
        int odoo_lead_id
    }
    stages {
        int id PK
        varchar name
        int position
        tinyint is_final
    }
    order_components {
        int id PK
        int order_id FK
        enum type
        enum status
    }
    order_engineers {
        int id PK
        int order_id FK
        int user_id FK
        tinyint is_primary
        int timer_total_seconds
    }
    order_updates {
        int id PK
        int order_id FK
        int user_id FK
        int stage_id FK
        json component_snapshot
    }
    order_photos {
        int id PK
        int order_id FK
        int update_id FK
        int user_id FK
        varchar url
    }
    password_resets {
        int id PK
        varchar email
        varchar token_hash
        tinyint used
    }
    odoo_sync_log {
        int id PK
        varchar sync_type
        varchar status
    }
    odoo_sync_errors {
        int id PK
        int sync_log_id FK
        int opportunity_id FK
    }
    opportunities_qualified {
        int id PK
        varchar title
        varchar outreach_status
        int odoo_lead_id
    }
```

> **Note:** The FK lines are **logical** relationships visible in the JOINs and write paths.
> Whether the live database declares them as enforced `FOREIGN KEY` constraints is unknown
> from code (no DDL exists). Several JOINs are `LEFT JOIN`, so the columns are nullable in
> practice (e.g. an order with no engineer has `primary_engineer_id IS NULL`).

---

## 3. Table reference

### 3.1 `users`

Identity and role table. Written on signup (`User.class.php:80`), Google auto-register
(`User.class.php:194`), login timestamp touch (`User.class.php:457`), and password reset
(`User.class.php:315`). Sensitive columns (`password_hash`, `google_id`) are stripped before
the row leaves the API (`User.class.php:439`).

| Column | Inferred type | Notes / FK |
|--------|---------------|------------|
| `id` | `INT` PK, auto-increment | `lastInsertId()` after signup (`User.class.php:93`). |
| `firstname` | `VARCHAR` | Falls back to the email local-part if omitted (`User.class.php:75`). |
| `lastname` | `VARCHAR` | Optional; from Google `family_name` on OAuth signup. |
| `email` | `VARCHAR`, unique (implied) | Lower-cased before insert/lookup (`User.class.php:56`); used as the lookup key everywhere. |
| `password_hash` | `VARCHAR(255)`, nullable | `password_hash(..., PASSWORD_DEFAULT)`; empty for Google-only accounts (`User.class.php:88`, `:124`). |
| `google_id` | `VARCHAR`, nullable | Google `sub`; set on OAuth (`User.class.php:196`, `:205`). Stripped from API output. |
| `avatar` | `VARCHAR`, nullable | Google `picture` URL; surfaced in dashboards/leaderboard (`Dashboard.class.php:519`, `:648`). |
| `role` | ENUM-like: `user` / `engineer` / `admin` | Validated in `signup` (`User.class.php:67`); default `user`. See §4.3. |
| `status` | ENUM-like: `active` / (suspended) | Inserted as `'active'` (`User.class.php:83`); login/verify reject any non-`active` value (`User.class.php:132`, `:394`). See §4.4. |
| `last_login_at` | `DATETIME`, nullable | Set by `touchLastLogin` (`User.class.php:457`). |
| `created_at` | `DATETIME` | `NOW()` on insert. |
| `updated_at` | `DATETIME` | `NOW()` on insert and on every mutation. |

### 3.2 `orders`

The central table. One row is both a customer **order** (`order_ref` `ORD-XXXX`) and an
engineer **job** (`job_ref` `JOB-XXXX`), derived from the same auto-increment `id`
(`Order.class.php:77`). Inserted as a placeholder then back-filled with refs and the first
stage (`Order.class.php:63`–`:93`).

| Column | Inferred type | Notes / FK |
|--------|---------------|------------|
| `id` | `INT` PK, auto-increment | Drives both human refs. |
| `order_ref` | `VARCHAR`, unique (implied) | `ORD-` + zero-padded id; written `''` then updated (`Order.class.php:78`, `:83`). |
| `job_ref` | `VARCHAR`, unique (implied) | `JOB-` + same padded id. |
| `user_id` | `INT` FK → `users.id` | The customer who placed the order (`Order.class.php:65`). |
| `agency` | `VARCHAR`, nullable | Free-text agency name. |
| `vehicle` | `VARCHAR` | Required at creation (`Order.class.php:58`). |
| `order_name` | `VARCHAR` | Required; the customer-facing order label (inserted from `data['name']`, `Order.class.php:65`). Frontend reads it as `order_name`/`name` (`src/lib/api.ts:273`). |
| `unit` | `VARCHAR`, nullable | Vehicle unit number / fleet id. |
| `upfit_type` | `VARCHAR` | Required at creation. |
| `subcategory` | ENUM-like: `basic` / `premium` / `elite` | Validated, defaults `basic` (`Order.class.php:49`). |
| `upfitter_config` | `JSON` / `LONGTEXT`, nullable | The full 3D builder config blob; `json_encode`d on write, `json_decode`d on read (`Order.class.php:177`). Source for component seeding. |
| `cost` | `DECIMAL` / `FLOAT` | Quote/cost; summed for revenue (`Dashboard.class.php:47`). |
| `status` | ENUM-like: `quote` / `in_progress` / `awaiting_parts` / `completed` / `cancelled` | Lifecycle field. Default `'quote'` on insert (`Order.class.php:68`). See §4.1. |
| `stage_id` | `INT` FK → `stages.id`, nullable | Current pipeline stage; seeded to `position = 1` (`Order.class.php:88`). |
| `primary_engineer_id` | `INT` FK → `users.id`, nullable | Set when a job is claimed (`Order.class.php:338`); `NULL` = unclaimed. |
| `progress` | `INT` (0–100) | Clamped 0–100 on update (`Order.class.php:439`, written `:483`). |
| `flagged` | `TINYINT(1)` | Carried up from a flagged update (`Order.class.php:506`); drives alerts. |
| `estimated_hours` | `DECIMAL` / `FLOAT`, nullable | Engineer estimate (`Order.class.php:691`). |
| `admin_notes` | `TEXT`, nullable | Surfaced in engineer flagged-alerts feed (`Dashboard.class.php:355`) and frontend (`src/lib/api.ts:683`). **Not written by any documented code path** — likely admin-set; flagged for Ch 16. |
| `odoo_lead_id` | `INT`, nullable | Odoo CRM lead id; back-filled after sync (`OdooMig.class.php:123`). `NULL` = never synced. |
| `created_at` | `DATETIME` | `NOW()` on insert; basis for completion-time and monthly metrics. |
| `updated_at` | `DATETIME` | `NOW()` on every mutation; basis for "latest active" ordering. |

> **Note:** `progress`, `flagged`, `estimated_hours`, `admin_notes`, and `odoo_lead_id` are
> never set by the `INSERT` in `createOrder` — they are added by later `UPDATE`s. They almost
> certainly carry DB-level defaults (`0` / `NULL`), but since there is no DDL this is inferred,
> not confirmed.

### 3.3 `stages`

Lookup table defining the ordered build pipeline. Read-only from the app's perspective — there
is no code that inserts stages, so this table must be **seeded manually** (see the runbook,
§6). Read in full by `getStages` (`Order.class.php:763`) and joined for stage names everywhere.

| Column | Inferred type | Notes / FK |
|--------|---------------|------------|
| `id` | `INT` PK, auto-increment | Referenced by `orders.stage_id` and `order_updates.stage_id`. |
| `name` | `VARCHAR` | Human label, e.g. "Order Placed" (`Order.class.php:127`). |
| `position` | `INT` | Pipeline order; `position = 1` is the seed stage for new orders (`Order.class.php:88`). Ordered `ASC` for display (`Order.class.php:764`). |
| `is_final` | `TINYINT(1)` | `1` marks the terminal stage; reaching it at `progress = 100` auto-completes the order (`Order.class.php:498`). Exposed to the frontend as `isFinal` (`src/lib/api.ts:422`). |

> **Warning:** No code seeds `stages`. If the table is empty, `createOrder`'s lookup of
> `position = 1` returns nothing and new orders are created with `stage_id = NULL` — the order
> still works but has no pipeline stage. The runbook in §6 includes a baseline seed.

### 3.4 `order_components`

Line items (lights and upfits) for an order, seeded from the builder config and reconciled
when the config changes. Seeded in `seedComponents` (`Order.class.php:792`), diffed in
`mergeComponents` (`Order.class.php:815`), and status-updated during engineer updates
(`Order.class.php:450`).

| Column | Inferred type | Notes / FK |
|--------|---------------|------------|
| `id` | `INT` PK, auto-increment | |
| `order_id` | `INT` FK → `orders.id` | All component queries scope by this. |
| `name` | `VARCHAR` | Human label, humanised from the ref id (`Order.class.php:900`). |
| `type` | ENUM-like: `light` / `upfit` | Written literally on seed (`Order.class.php:793`, `:803`). |
| `ref_id` | `VARCHAR` | The catalog `lightId` / `upfitId`; the merge key together with `type`. |
| `qty` | `INT` | Count of identical lights grouped together; upfits always `1` (`Order.class.php:789`, `:804`). |
| `status` | ENUM-like: `pending` / `in_progress` / `installed` / `issue` | Default `'pending'` on seed; updated by engineers against a whitelist (`Order.class.php:445`). See §4.2. |
| `updated_at` | `DATETIME`, nullable | Set on status/qty changes (`Order.class.php:452`, `:888`). No `created_at` is referenced in any query. |

### 3.5 `order_engineers`

Join table linking engineers to orders, carrying the primary/collaborator flag and the
per-engineer work timer. Written on claim (primary, `Order.class.php:347`) and assign
(collaborator, `Order.class.php:397`), both with `INSERT IGNORE`.

| Column | Inferred type | Notes / FK |
|--------|---------------|------------|
| `id` | `INT` PK, auto-increment | Selected as a presence check (`Order.class.php:537`). |
| `order_id` | `INT` FK → `orders.id` | Part of the unique pair (see note). |
| `user_id` | `INT` FK → `users.id` | The assigned engineer. |
| `is_primary` | `TINYINT(1)` | `1` = primary (claimer), `0` = collaborator. Ordered `is_primary DESC` (`Order.class.php:972`). |
| `assigned_at` | `DATETIME` | `NOW()` on insert; ordering key for "my jobs". |
| `timer_started_at` | `DATETIME`, nullable | Set on `startTimer`, cleared to `NULL` on `stopTimer` (`Order.class.php:621`, `:659`). `NOT NULL` = timer running. |
| `timer_total_seconds` | `INT` | Accumulated work seconds; incremented by elapsed on stop (`Order.class.php:655`). Live total adds the running session via `TIMESTAMPDIFF` (`Order.class.php:965`). |

> **Note — implied unique key.** `INSERT IGNORE` on `(order_id, user_id)` only behaves
> idempotently if there is a **UNIQUE constraint** on that pair. The code relies on this to
> avoid duplicate assignments (`Order.class.php:347`, `:397`); confirm/declare it when
> recreating the schema (§6).

### 3.6 `order_updates`

The immutable engineer activity log. One row per `submitUpdate` (`Order.class.php:466`),
carrying a JSON snapshot of all components at that moment. Drives the tracking timeline and
the dashboard activity feed.

| Column | Inferred type | Notes / FK |
|--------|---------------|------------|
| `id` | `INT` PK, auto-increment | Referenced by `order_photos.update_id`. |
| `order_id` | `INT` FK → `orders.id` | |
| `user_id` | `INT` FK → `users.id` | The authoring engineer. |
| `stage_id` | `INT` FK → `stages.id`, nullable | Stage at the time of the update; nullable when no stage change. |
| `progress` | `INT` (0–100) | Snapshot of progress entered. |
| `note` | `VARCHAR(500)`, nullable | Trimmed to 500 chars (`Order.class.php:440`). |
| `flagged` | `TINYINT(1)` | `1` raises an issue flag (also propagated to `orders.flagged`). |
| `component_snapshot` | `JSON` / `LONGTEXT` | `json_encode` of `{id,name,type,qty,status}` per component at update time (`Order.class.php:459`, `:469`). Decoded on read (`Order.class.php:937`). |
| `created_at` | `DATETIME` | `NOW()` on insert; the timeline sort key. No `updated_at` (log rows are append-only). |

### 3.7 `order_photos`

Photos uploaded against a job update, stored in S3 with the URL persisted here. Written in
`uploadPhotos` (`Order.class.php:567`).

| Column | Inferred type | Notes / FK |
|--------|---------------|------------|
| `id` | `INT` PK, auto-increment | |
| `order_id` | `INT` FK → `orders.id` | |
| `update_id` | `INT` FK → `order_updates.id`, nullable | Groups photos under an update (`Order.class.php:942`); nullable so photos can exist without an update row. |
| `user_id` | `INT` FK → `users.id` | The uploading engineer. |
| `url` | `VARCHAR` | S3 object URL returned by the bucket helper. |
| `caption` | `VARCHAR(500)`, nullable | Trimmed to 500 chars (`Order.class.php:550`). |
| `stage_label` | `VARCHAR(100)`, nullable | Trimmed to 100 chars (`Order.class.php:551`). |
| `created_at` | `DATETIME` | `NOW()` on insert; photo sort key. |

### 3.8 `password_resets`

Single-use, time-limited password-reset tokens (stored hashed). Written in
`requestPasswordReset` (`User.class.php:267`), consumed in `resetPassword` (`User.class.php:310`).

| Column | Inferred type | Notes / FK |
|--------|---------------|------------|
| `id` | `INT` PK, auto-increment | |
| `email` | `VARCHAR` | The requesting email (not a FK; matched by value). |
| `token_hash` | `VARCHAR(64)` | `sha256` hex of the raw token (`User.class.php:258`) — the raw token is never stored. |
| `expires_at` | `DATETIME` | `now + 1 hour`; checked `> NOW()` on redeem (`User.class.php:300`). |
| `used` | `TINYINT(1)` | `0` open, `1` consumed/superseded. Older open tokens are bulk-marked used on a new request (`User.class.php:262`). |
| `created_at` | `DATETIME` | `NOW()`; tiebreak when multiple rows match. |

---

## 4. Enumerated value sets

These value sets are enforced in PHP. Storage type (true `ENUM` vs `VARCHAR`) is inferred —
the value lists themselves are canonical.

### 4.1 `orders.status` — order/job lifecycle

| Value | Meaning | Set by |
|-------|---------|--------|
| `quote` | Created, unclaimed; customer may still edit config or cancel. | `createOrder` default (`Order.class.php:68`). |
| `in_progress` | Claimed by a primary engineer; build underway. | `claimJob` (`Order.class.php:339`). |
| `awaiting_parts` | Blocked pending parts. | Admin override only (`Order.class.php:710`). |
| `completed` | Finished. | Auto on final stage at 100% (`Order.class.php:499`) or admin override. |
| `cancelled` | Withdrawn. | Customer (quote-only) or admin (`Order.class.php:247`). |

The full allowed set for the admin override is enumerated at `Order.class.php:710`. Transition
rules and who may trigger each are detailed in [Chapter 11](11-chapter-order-and-job-lifecycle-technical.md)
and narrated in [Chapter 02](02-chapter-business-logic-and-workflow-flows.md).

### 4.2 `order_components.status` — component lifecycle

`pending` → `in_progress` → `installed`, with `issue` as a flagged side-state. Whitelisted at
`Order.class.php:445` (`['pending','in_progress','installed','issue']`); any other value in an
update payload is silently skipped (`Order.class.php:447`).

### 4.3 `users.role`

`user` (customer) · `engineer` · `admin`. Validated on signup at `User.class.php:67`; invalid
values fall back to `user`. The role is embedded in the JWT (`User.class.php:336`) and drives
all dashboard branching (`Dashboard.class.php:29`).

### 4.4 `users.status`

Only `active` is written by code (`User.class.php:83`, `:197`). Login and token verification
reject any non-`active` value with "account suspended" (`User.class.php:132`, `:394`),
implying at least a `suspended` state exists, but the suspended value string is **not set
anywhere in code** — flagged for Ch 16.

### 4.5 Odoo sync enums

- `odoo_sync_log.status`: `running` → `completed` / `errors` (`Odoo.class.php:318`, `:413`).
- `opportunities_qualified.outreach_status`: `pending` → `synced` (`Odoo.class.php:326`, `:364`).
- `opportunities_qualified.bid_status`, `priority`: mapped to Odoo stage/priority ids
  (`Odoo.class.php:44`, `:54`); the local value set is data-driven, not enumerated in code.

---

## 5. The Odoo integration tables (separate subsystem)

> **Note:** Two distinct Odoo integrations exist. `OdooMig.class.php` syncs **platform orders**
> to Odoo and only touches `orders.odoo_lead_id` (§3.2) — it has no tables of its own.
> `Odoo.class.php` is a **separate, batch lead-sync** subsystem that reads from
> `opportunities_qualified` (a pre-existing, externally-populated table) and logs runs. These
> tables are not part of the upfit order flow; they are documented here for completeness.
> Details of the integrations live in [Chapter 14 — Integrations](14-chapter-integrations.md).

### 5.1 `odoo_sync_log`

One row per sync run. Created `running` (`Odoo.class.php:317`), finalized with counts and
duration (`Odoo.class.php:415`).

| Column | Inferred type | Notes |
|--------|---------------|-------|
| `id` | `INT` PK | |
| `sync_type` | `VARCHAR` | `'pending'` (create) or `'update'` (back-sync). |
| `started_at` | `DATETIME` | `NOW()` on create. |
| `completed_at` | `DATETIME`, nullable | Set on finish. |
| `duration_seconds` | `INT`, nullable | `TIMESTAMPDIFF(SECOND, started_at, NOW())` or computed in PHP. |
| `status` | ENUM-like: `running` / `completed` / `errors` | |
| `opportunities_total` | `INT`, nullable | Rows processed. |
| `opportunities_synced` | `INT`, nullable | Succeeded. |
| `opportunities_failed` | `INT`, nullable | Failed. |

### 5.2 `odoo_sync_errors`

One row per failed opportunity in a run. Written by `logSyncError` (`Odoo.class.php:1119`).

| Column | Inferred type | Notes / FK |
|--------|---------------|------------|
| `id` | `INT` PK | |
| `sync_log_id` | `INT` FK → `odoo_sync_log.id` | The run this error belongs to. |
| `opportunity_id` | `INT` FK → `opportunities_qualified.id` | The opportunity that failed. |
| `notice_id` | `VARCHAR`, nullable | External notice identifier. |
| `error_message` | `TEXT` | |
| `error_trace` | `TEXT`, nullable | Optional stack trace. |
| `created_at` | `DATETIME` | `NOW()`. |

### 5.3 `opportunities_qualified`

A **pre-existing, externally populated** table of qualified sales opportunities. The code only
reads it and writes back sync metadata; it never creates rows. The columns below are the ones
**referenced in code** (`Odoo.class.php:325`, `:362`, `:451`, `:480`+); the table almost
certainly has more.

| Column | Inferred type | Notes |
|--------|---------------|-------|
| `id` | `INT` PK | |
| `title` | `VARCHAR` | Lead name. |
| `agency`, `contact_person`, `contact_email`, `contact_phone` | `VARCHAR`, nullable | Lead contact fields. |
| `award_amount` | `DECIMAL`, nullable | → Odoo `expected_revenue`. |
| `win_probability` | `DECIMAL`, nullable | → Odoo `probability`. |
| `bid_status`, `priority`, `type` | `VARCHAR`, nullable | Mapped to Odoo stage/priority. |
| `response_deadline`, `qualified_date` | `DATETIME`, nullable | |
| `place_of_performance`, `matched_services`, `documents` | `JSON`/`TEXT`, nullable | `json_decode`d on read. |
| `bid_analysis`, `cold_email`, `internal_notes` | `TEXT`, nullable | Notes pushed to Odoo chatter. |
| `notice_id`, `assigned_to` | `VARCHAR`, nullable | External id / assignee. |
| `outreach_status` | ENUM-like: `pending` / `synced` | Sync state. |
| `odoo_lead_id` | `INT`, nullable | Set after a successful sync (`Odoo.class.php:365`). |
| `odoo_synced_at`, `odoo_last_updated` | `DATETIME`, nullable | Sync timestamps. |

---

## 6. Runbook — recreate the schema from scratch

> **Runbook:** Build a `CREATE TABLE` baseline from the documented model. Because no
> authoritative DDL exists, the goal is a working baseline that satisfies every query in the
> backend classes; tighten types/indexes afterward against the live database if one is
> available.

1. **Treat the live database as canonical first.** If any environment has a running database,
   dump it (`mysqldump --no-data <db>`) and use that as the source of truth — it will have the
   real types, defaults, and indexes this chapter can only infer. Commit that dump to the repo
   to close the migrations gap (tracked in Ch 16).

2. **If no live DB exists, create tables from this model.** Order matters because of the
   logical foreign keys. Create in this sequence: `users`, `stages`, `orders`,
   `order_components`, `order_engineers`, `order_updates`, `order_photos`, `password_resets`,
   then the Odoo group (`opportunities_qualified`, `odoo_sync_log`, `odoo_sync_errors`).

3. **Apply these non-obvious constraints the code depends on:**
   - `users.email` — UNIQUE (lookups assume one row per email).
   - `orders.order_ref`, `orders.job_ref` — UNIQUE.
   - `order_engineers (order_id, user_id)` — **UNIQUE** (the `INSERT IGNORE` idempotency in
     claim/assign relies on it — `Order.class.php:347`).
   - Default `orders.status = 'quote'`, `orders.progress = 0`, `orders.flagged = 0`.
   - Default `order_components.status = 'pending'`, `order_engineers.timer_total_seconds = 0`.
   - Index `orders.user_id`, `orders.primary_engineer_id`, `orders.stage_id`,
     `orders.status` (every dashboard query filters/sorts on these).
   - Index `order_components.order_id`, `order_updates.order_id`, `order_photos.update_id`.

4. **Seed `stages`.** No code creates stages, and `createOrder` needs `position = 1` to exist
   (`Order.class.php:88`). Insert an ordered pipeline, marking the last as final, e.g.:
   ```sql
   INSERT INTO stages (name, position, is_final) VALUES
     ('Order Placed',      1, 0),
     ('Parts Ordered',     2, 0),
     ('Installation',      3, 0),
     ('Quality Check',     4, 0),
     ('Ready for Pickup',  5, 1);
   ```
   The exact labels/count are a business decision; only the `position = 1` seed and a single
   `is_final = 1` terminal row are structurally required.

5. **Create a baseline `users.status` value set.** Add `suspended` alongside `active` so the
   suspension checks (`User.class.php:132`) have a value to compare against — currently only
   `active` is ever written (§4.4).

6. **Verify against the queries.** Smoke-test by exercising the real code paths: sign up a
   user, create an order (confirms refs + stage seed + component seeding), claim it as an
   engineer (confirms `order_engineers` unique key), submit an update with components and a
   photo (confirms `order_updates`/`order_photos`), and load each dashboard role (confirms all
   JOINs and aggregate columns resolve). Any "unknown column" error reveals a column this
   inferred model missed — add it and record the correction in Ch 16.

> **Warning:** Do not treat the seed DDL above as authoritative. It is a *reconstruction*. The
> single highest-value action for this codebase is to capture the real schema as a checked-in
> migration/dump and make *it* the source of truth. This is logged as a priority gap in
> [Chapter 16](16-chapter-roadmap-known-gaps-and-glossary.md).

---

## See also
**Why this exists →** [Chapter 02 — Business Logic & Workflow Flows](02-chapter-business-logic-and-workflow-flows.md) — the business rules these tables encode.

- [Chapter 11 — Order & Job Lifecycle (Technical)](11-chapter-order-and-job-lifecycle-technical.md) — the `Order` class methods that read and write these tables.
- [Chapter 09 — Backend Architecture & API Reference](09-chapter-backend-architecture-and-api-reference.md) — how queries are issued and how rows are returned to clients.
- [Chapter 13 — Authentication & Authorization](13-chapter-authentication-and-authorization.md) — `users`, `password_resets`, and role/status usage.
- [Chapter 14 — Integrations](14-chapter-integrations.md) — the Odoo sync subsystems behind `odoo_lead_id` and the `odoo_sync_*` tables.
- [Chapter 16 — Roadmap, Known Gaps & Glossary](16-chapter-roadmap-known-gaps-and-glossary.md) — missing migrations, the unset `admin_notes`/`suspended` paths, and inferred-type risks.
