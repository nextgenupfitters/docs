# Chapter 11 — Order & Job Lifecycle (Technical)

> This chapter is the implementation companion to the business workflows in Chapter 02. It
> documents the *code* that drives an order from a saved 3D configuration through engineer
> claim, progress updates, photo uploads, time tracking, and auto-completion — the methods,
> SQL, and trigger points inside `Order.class.php` and the two endpoints that expose it.

**Audience:** Backend engineers maintaining or extending the order/job pipeline.
**Prerequisites:** [Chapter 09 — Backend Architecture & API Reference](09-chapter-backend-architecture-and-api-reference.md)
for the request lifecycle and response envelope; [Chapter 12 — Data Model & Database](12-chapter-data-model-and-database.md)
for the tables touched here. For the *business* rationale behind every rule, read
[Chapter 02 — Business Logic & Workflow Flows](02-chapter-business-logic-and-workflow-flows.md) first.
**In this chapter:**
- The single `Order` class and its public-method surface
- Order creation: ref generation, stage seeding, component seeding, Odoo sync
- Component seeding vs. merging (preserving engineer-set statuses)
- Detail assembly: components, updates+photos, engineers with a live timer
- The engineer path: claim, assign, submit update, upload photos, timers, estimates
- Status transitions and their guards
- A runbook tracing one order from creation to completion in code

---

## 1. Where the logic lives

The entire order→job pipeline is implemented in **one class**, `Order`
(`builder-backend/libs/Order.class.php:16`), instantiated per request by two thin endpoint
routers:

| Endpoint file | Faces | Auth | Routes (`?task=`) |
|---------------|-------|------|-------------------|
| `builder-backend/api/v1/orders.php` | Customers (also admin/engineer) | Bearer token, any role | `create`, `list`, `detail`, `update_config`, `cancel`, `set_status`, `stages` |
| `builder-backend/api/v1/jobs.php` | Engineers & admins | Bearer token, role ∈ {engineer, admin} | `available`, `mine`, `detail`, `claim`, `assign_engineer`, `submit_update`, `upload_photos`, `start_timer`, `stop_timer`, `set_est_hours` |

Both routers follow the same shape: `require` the bootstrap, construct `new Order()`, read
`$_GET['task']`, verify the JWT via `$USCl->verifyUser()`, then `switch` on the task and hand
off to an `Order` method, wrapping the result in `Output::json(...)`
(`builder-backend/api/v1/orders.php:35`, `builder-backend/api/v1/jobs.php:34`). The class
returns plain associative arrays (`['success' => bool, ...]`); the router maps `success` to a
2xx/4xx HTTP code. Every `Order` method opens its own DB access through the shared
`PDOClass` singleton acquired in the constructor (`builder-backend/libs/Order.class.php:25`).

> **Note — one row, two refs.** Every order is simultaneously a customer **order** and an
> engineer **job**. There is no separate jobs table — `jobs.php` reads and writes the same
> `orders` row through the same `Order` class, differing only in which methods it calls and
> the role gate it applies. The dual identity is encoded as two human refs, `ORD-XXXX` and
> `JOB-XXXX`, derived from the same auto-increment id (§3).

### 1.1 `Order` public-method index

| Method | Purpose | Key tables touched | Source |
|--------|---------|--------------------|--------|
| `createOrder(userId, data)` | Insert order, mint refs, seed stage + components, Odoo sync | `orders`, `stages`, `order_components` | `:42` |
| `getOrdersByUser(userId)` | List a customer's orders (with stage + engineer name) | `orders`, `stages`, `users` | `:121` |
| `getOrderById(orderId, requesterId=0)` | Full detail: components, updates+photos, engineers | `orders`, `stages`, `users`, `order_components`, `order_updates`, `order_photos`, `order_engineers` | `:148` |
| `updateConfig(orderId, userId, config)` | Replace `upfitter_config`, re-merge components (quote/in_progress only) | `orders`, `order_components` | `:192` |
| `cancelOrder(orderId, userId)` | Customer cancel (quote only), Odoo sync | `orders` | `:227` |
| `getAvailableJobs()` | Unclaimed jobs (quote + no primary engineer) with component count | `orders`, `stages`, `order_components` | `:270` |
| `getMyJobs(engineerId)` | Jobs the engineer is primary or collaborator on | `order_engineers`, `orders`, `stages`, `users` | `:291` |
| `claimJob(orderId, engineerId)` | Become primary, transition to `in_progress`, Odoo sync | `orders`, `order_engineers` | `:317` |
| `assignEngineer(orderId, requesterId, engineerId, role)` | Add a collaborator (primary or admin only) | `orders`, `order_engineers` | `:374` |
| `submitUpdate(orderId, engineerId, data)` | Log progress, update component statuses, snapshot, maybe auto-complete, Odoo sync | `orders`, `order_components`, `order_updates`, `stages` | `:415` |
| `uploadPhotos(orderId, engineerId, updateId, photosData, s3)` | Push photos to S3, record rows, Odoo sync | `order_engineers`, `order_photos` | `:533` |
| `startTimer(orderId, engineerId)` | Stamp `timer_started_at` | `order_engineers` | `:604` |
| `stopTimer(orderId, engineerId)` | Accumulate elapsed seconds into `timer_total_seconds` | `order_engineers` | `:632` |
| `setEstimatedHours(orderId, engineerId, hours)` | Set order ETA, Odoo sync | `orders` | `:679` |
| `setStatus(orderId, status, role)` | Admin manual status override, Odoo sync | `orders` | `:708` |
| `getStages()` | Full ordered stage list (public) | `stages` | `:761` |

Private helpers: `seedComponents`, `mergeComponents`, `humaniseLightId`, `getComponents`,
`getUpdates`, `getEngineers`, and the `err()` array builder
(`builder-backend/libs/Order.class.php:778`–`:983`).

---

## 2. Status & component state machines (implementation)

Two enumerated lifecycles run through this class. Both are enforced in PHP, not by DB
constraints.

- **Order status** — `quote → in_progress → (awaiting_parts) → completed`, with `cancelled`
  as a terminal off-ramp. The full allowed set is asserted only inside `setStatus`:
  `['quote', 'in_progress', 'awaiting_parts', 'completed', 'cancelled']`
  (`builder-backend/libs/Order.class.php:710`).
- **Component status** — `pending → in_progress → installed`, with `issue` as a flag state.
  The allowed set is asserted in `submitUpdate`:
  `['pending', 'in_progress', 'installed', 'issue']`
  (`builder-backend/libs/Order.class.php:445`).

### 2.1 Status-transition implementation rules

Each transition has exactly one trigger method and a guard that rejects it otherwise.

| Transition | Trigger method | Guard (rejected unless…) | Source |
|------------|----------------|--------------------------|--------|
| (none) → `quote` | `createOrder` | always — new rows insert with `status='quote'` | `:68` |
| `quote` → `in_progress` | `claimJob` | order exists, `status='quote'`, `primary_engineer_id` is NULL | `:328`, `:332` |
| `quote` → `cancelled` | `cancelOrder` | requester is the order owner **and** `status='quote'` | `:238`, `:242` |
| → `completed` (auto) | `submitUpdate` | `stage_id` set, `progress===100`, **and** that stage's `is_final=1` | `:493`, `:498` |
| any (allowed) → any (allowed) | `setStatus` | requester role is `admin`; target in allowed set; not a no-op | `:712`, `:716`, `:733` |
| (carry) → `flagged=1` | `submitUpdate` | the update payload's `flagged` is truthy | `:505` |

> **Warning — `awaiting_parts` has no automatic path.** It is a valid status value but is only
> reachable through an admin `setStatus` override; no engineer action transitions an order into
> it. There is also no code path that moves an order *out* of `awaiting_parts` other than
> another `setStatus` override. This is intentional (admin-driven) but worth knowing when
> reasoning about the state graph. See [Chapter 02](02-chapter-business-logic-and-workflow-flows.md)
> for the business framing.

> **Warning — transitions are not transactional.** `claimJob` and `submitUpdate` each issue
> several sequential `UPDATE`/`INSERT` statements without a wrapping DB transaction. A failure
> midway (e.g. between the `orders` update and the `order_engineers` insert in `claimJob`)
> leaves the row partially transitioned. See [Chapter 16](16-chapter-roadmap-known-gaps-and-glossary.md).

---

## 3. Order creation

`createOrder(int $userId, array $data)` (`builder-backend/libs/Order.class.php:42`) is the
customer entry point, reached from `orders.php` task `create`. It runs in five phases.

**Phase 1 — validate & normalise.** It trims `vehicle`, `name`, `unit`, `upfit_type`,
`agency`; coerces `cost` to float; and constrains `subcategory` to the set
`['basic','premium','elite']`, defaulting to `basic`
(`builder-backend/libs/Order.class.php:49`). `upfitter_config` is accepted as either a JSON
string or an array (in which case it is `json_encode`d) (`:52`). It rejects the request unless
`name`, `vehicle`, and `upfit_type` are all present (`:58`).

> **Note — double validation.** The endpoint also pre-checks `vehicle` and `upfit_type`
> (`builder-backend/api/v1/orders.php:48`) and returns HTTP 422 before the class is called;
> the class repeats the check (and adds `name`) as a defensive guard.

**Phase 2 — insert placeholder, then derive refs.** The row is inserted first with empty
`order_ref`/`job_ref` so the auto-increment `id` exists, then the two refs are derived by
zero-padding that id to four digits and written back:

```php
$id  = (int) $this->db->lastInsertId();
$pad = str_pad((string) $id, 4, '0', STR_PAD_LEFT);
$orderRef = 'ORD-' . $pad;   // e.g. ORD-0042
$jobRef   = 'JOB-' . $pad;   // e.g. JOB-0042
$this->db->execute(
    "UPDATE orders SET order_ref = ?, job_ref = ? WHERE id = ?",
    [$orderRef, $jobRef, $id]
);
```
— `builder-backend/libs/Order.class.php:72`

> **Note — refs are not zero-collision-safe long term.** The four-digit pad is cosmetic; ids
> above 9999 simply produce longer refs (`ORD-12345`). The pad is not a uniqueness mechanism —
> the auto-increment id is.

**Phase 3 — seed the first stage.** The order is pointed at the stage with `position = 1`
("Order Placed") if one exists (`builder-backend/libs/Order.class.php:88`). If no stages are
configured, `stage_id` is left NULL.

**Phase 4 — seed components** from `upfitter_config` via `seedComponents` (§5), but only when a
config was supplied (`:97`).

**Phase 5 — Odoo sync, then return detail.** `OdooMig::onOrderCreated($id)` is called inside a
`try/catch` that swallows and logs any exception, so a CRM outage never fails the order
(`builder-backend/libs/Order.class.php:102`). The method finally returns the freshly assembled
detail via `getOrderById($id)` (§6). Odoo trigger points are detailed in
[Chapter 14](14-chapter-integrations.md).

---

## 4. The engineer update flow (end to end)

`submitUpdate` is the busiest method: it validates assignment, writes component statuses, takes
a snapshot, logs the update, fires Odoo, advances stage/progress, and may auto-complete — in
that order.

```mermaid
sequenceDiagram
    participant Eng as Engineer client
    participant J as jobs.php (?task=submit_update)
    participant O as Order::submitUpdate
    participant DB as MySQL
    participant Od as OdooMig

    Eng->>J: POST id, stage_id, progress, note, flagged, components[]
    J->>O: submitUpdate(id, engineerId, data)
    O->>DB: SELECT order + oe.user_id (assignment check)
    alt not assigned / completed / cancelled
        O-->>J: err(403 / 400)
    else proceed
        loop each component {id,status}
            O->>DB: UPDATE order_components SET status WHERE id AND order_id
        end
        O->>DB: SELECT component snapshot (id,name,type,qty,status)
        O->>DB: INSERT order_updates (… component_snapshot=JSON …)
        O->>Od: onEngineerUpdate(orderId, updateId)
        O->>DB: SELECT stages.is_final (only if stage_id && progress==100)
        O->>DB: UPDATE orders SET stage_id?, progress, [status='completed'], [flagged=1]
        O-->>J: success {update_id, auto_completed}
    end
```

### 4.1 Assignment guard

The opening query LEFT JOINs `order_engineers` on the requesting engineer and rejects the
update if no assignment row exists, or if the order is already terminal:

```php
$order = $this->db->fetch(
    "SELECT o.id, o.status, oe.user_id AS assigned
     FROM   orders o
     LEFT   JOIN order_engineers oe ON oe.order_id = o.id AND oe.user_id = ?
     WHERE  o.id = ? LIMIT 1",
    [$engineerId, $orderId]
);
if (empty($order['assigned'])) {
    return $this->err('You are not assigned to this job', 403);
}
```
— `builder-backend/libs/Order.class.php:417`, `:430`

This is the same membership test used by `uploadPhotos`, `startTimer`, `stopTimer`, and
`setEstimatedHours` — any assigned engineer (primary *or* collaborator) may act; ownership of
the order (the customer) is irrelevant here.

### 4.2 Input clamping

`progress` is clamped to `0..100`, `note` is trimmed and truncated to 500 chars, `flagged` is
coerced to `0/1` (`builder-backend/libs/Order.class.php:438`). Component updates skip any entry
missing an `id` or carrying a status outside the allowed set (`:446`).

### 4.3 The component snapshot

Immediately after applying the per-component status writes, the method captures the *current*
state of all components and stores it as JSON on the update row:

```php
$snapshot = $this->db->fetchAll(
    "SELECT id, name, type, qty, status FROM order_components WHERE order_id = ?",
    [$orderId]
);
// …later, in the INSERT…
json_encode($snapshot)
```
— `builder-backend/libs/Order.class.php:459`, `:469`

This gives each `order_updates` row an immutable point-in-time record of the build sheet, so
the tracking timeline can show component state *as it was* at each update even after later
edits. On read, `getUpdates` decodes the snapshot back to an array (`:937`).

### 4.4 Stage advance & auto-completion

After logging, the method builds a dynamic `SET` clause. `progress` always updates; `stage_id`
updates only if provided. The auto-complete check fetches the target stage's `is_final` flag
and appends `status = 'completed'` only when the stage is final **and** progress is exactly
100:

```php
if ($stageId && $progress === 100) {
    $stage = $this->db->fetch("SELECT is_final FROM stages WHERE id = ? LIMIT 1", [$stageId]);
    if ($stage && (int) $stage['is_final'] === 1) {
        $setClause .= ", status = 'completed'";
        $autoComplete = true;
    }
}
```
— `builder-backend/libs/Order.class.php:493`

> **Warning — auto-complete is not a status guard.** Because the only `status` transition here
> is the conditional append above, an engineer can submit an update on an `in_progress` order
> and have it jump straight to `completed` without passing through `awaiting_parts`. Likewise,
> `submitUpdate` does not itself fire an Odoo `onStatusChange` for the auto-completion — it
> fires `onEngineerUpdate` *before* the status flips (`:477`), so the completion event reaches
> Odoo only as part of the engineer-update chatter, not as a discrete status change. Noted for
> [Chapter 16](16-chapter-roadmap-known-gaps-and-glossary.md).

---

## 5. Component seeding & merging

Components (`order_components`) are the per-light/per-upfit build checklist an engineer ticks
off. They are derived from the same `upfitter_config` blob the 3D builder saves — never entered
by hand.

### 5.1 `seedComponents` — first population

Called only on creation. It decodes the config, groups `installedLights` by `lightId` to
produce a `qty`, inserts one `light` component per distinct light id, then inserts one `upfit`
component per `installedUpfits` entry (always `qty = 1`). Every row starts `status = 'pending'`:

```php
foreach ($config['installedLights'] ?? [] as $light) {
    $lightId = $light['lightId'] ?? 'Unknown Light';
    $lightGroups[$lightId] = ($lightGroups[$lightId] ?? 0) + 1;
}
foreach ($lightGroups as $lightId => $qty) {
    $this->db->execute(
        "INSERT INTO order_components (order_id, name, type, ref_id, qty, status)
         VALUES (?, ?, 'light', ?, ?, 'pending')",
        [$orderId, $this->humaniseLightId($lightId), $lightId, $qty]
    );
}
```
— `builder-backend/libs/Order.class.php:786`

The display `name` comes from `humaniseLightId`, which splits camelCase and kebab/snake-case
into title-cased words: `"lightbar-top-led" → "Lightbar Top Led"`
(`builder-backend/libs/Order.class.php:900`). The raw id is preserved in `ref_id`.

### 5.2 `mergeComponents` — reconcile on config change

Called by `updateConfig` whenever the customer (or admin) re-saves a layout. Unlike
`seedComponents`, it must **not** wipe statuses an engineer has already set. It builds a
`desired` map keyed by `"type:ref_id"`, loads the existing rows into an `existingMap` on the
same key, then reconciles by set difference:

| Set operation | Action | Source |
|---------------|--------|--------|
| `existing − desired` | `DELETE` the removed component | `:865` |
| `desired − existing` | `INSERT` the new component (`status='pending'`) | `:873` |
| `desired ∩ existing` | `UPDATE qty` only if the count changed — **status untouched** | `:883` |

```php
foreach (array_intersect($desiredKeys, $existingKeys) as $key) {
    $c = $desired[$key]; $curr = $existingMap[$key];
    if ((int) $curr['qty'] !== (int) $c['qty']) {
        $this->db->execute(
            "UPDATE order_components SET qty = ?, updated_at = NOW() WHERE id = ?",
            [(int) $c['qty'], (int) $curr['id']]
        );
    }
}
```
— `builder-backend/libs/Order.class.php:883`

The key insight: a component that survives a config edit keeps its row id and its
engineer-set status. Only genuinely added/removed ids are mutated.

> **Note — `updateConfig` allows edits during `in_progress`.** Despite the docblock saying
> "only while status = quote", the actual guard accepts both `quote` and `in_progress`
> (`builder-backend/libs/Order.class.php:207`). `mergeComponents` exists precisely so that a
> mid-build config change does not reset the engineer's progress on unchanged items.

---

## 6. Detail assembly — `getOrderById`

`getOrderById($orderId, $requesterId = 0)` (`builder-backend/libs/Order.class.php:148`) is the
single read used by both `orders.php` and `jobs.php` `detail` tasks, and internally by
`createOrder`/`claimJob` to return the freshly mutated record.

1. **Header query** — one JOIN-heavy `SELECT` pulls the order plus `stage_name`,
   `stage_position`, `stage_is_final`, the primary engineer's name, and the customer's name and
   email (`:150`).
2. **Ownership guard** — if `requesterId > 0` and it does not match `user_id`, the method
   returns `null` (the endpoint turns that into a 404). Passing `0` skips the check, which is
   how engineers/admins view any order (`:172`; endpoint sets the arg at
   `builder-backend/api/v1/orders.php:80`).
3. **Decode config** — `upfitter_config` JSON is decoded to an array (`:177`).
4. **Compose children** — three private helpers attach `components`, `updates`, and
   `engineers` (`:181`).

The `updates` helper returns each `order_updates` row with its decoded `component_snapshot` and
an attached `photos` array (joined from `order_photos` by `update_id`), newest-first
(`builder-backend/libs/Order.class.php:921`).

The `engineers` helper is where the **live timer** is computed in SQL — a running engineer's
elapsed seconds are added to their stored total on the fly:

```sql
CASE
  WHEN oe.timer_started_at IS NOT NULL
  THEN oe.timer_total_seconds + TIMESTAMPDIFF(SECOND, oe.timer_started_at, NOW())
  ELSE oe.timer_total_seconds
END AS live_total_seconds
```
— `builder-backend/libs/Order.class.php:964`

So a client polling `detail` sees a ticking total without the timer ever being persisted
mid-session; persistence happens only at `stopTimer` (§8).

---

## 7. Claim → in_progress

`claimJob` is the atomic-by-intent transition from an available quote to a started job.

```mermaid
sequenceDiagram
    participant Eng as Engineer client
    participant J as jobs.php (?task=claim)
    participant O as Order::claimJob
    participant DB as MySQL
    participant Od as OdooMig

    Eng->>J: POST id
    J->>O: claimJob(id, engineerId)
    O->>DB: SELECT status, primary_engineer_id
    alt not found
        O-->>J: err(404)
    else status != 'quote'
        O-->>J: err("already claimed / not available")
    else primary_engineer_id set
        O-->>J: err("already has a primary engineer")
    else available
        O->>DB: UPDATE orders SET primary_engineer_id, status='in_progress'
        O->>DB: INSERT IGNORE order_engineers (is_primary=1)
        O->>Od: onStatusChange(id, 'quote', 'in_progress')
        O->>DB: getOrderById(id)  %% returns full job
        O-->>J: success {job}
    end
```

The double guard — `status === 'quote'` **and** `primary_engineer_id` empty
(`builder-backend/libs/Order.class.php:328`, `:332`) — is what prevents two engineers from
claiming the same job, though it is a check-then-act sequence, not a locked transaction (see
the transactionality warning in §2.1). The collaborator table is seeded with the primary via
`INSERT IGNORE … is_primary=1` (`:346`), so the primary also appears in `order_engineers` and
therefore in the assignment checks used by `submitUpdate`, timers, and photos.

`assignEngineer` (`:374`) adds a *collaborator*: it permits the action only if the requester is
the primary engineer or an admin, refuses if the job is `completed`/`cancelled`, and inserts
with `is_primary=0` (`:388`, `:392`, `:396`).

---

## 8. Time tracking math

Timers are stored per engineer per order on `order_engineers`, split across two columns:
`timer_started_at` (a running session's start, NULL when stopped) and `timer_total_seconds`
(the accumulated committed total).

- **`startTimer`** refuses if `timer_started_at` is already set, otherwise stamps it `NOW()`
  (`builder-backend/libs/Order.class.php:616`, `:620`).
- **`stopTimer`** computes the session length in the DB with `TIMESTAMPDIFF(SECOND, started, NOW())`,
  adds it to the stored total, then clears `timer_started_at` and writes the new total:

```php
$elapsed = (int) $this->db->fetch(
    "SELECT TIMESTAMPDIFF(SECOND, ?, NOW()) AS secs",
    [$row['timer_started_at']]
)['secs'];
$newTotal = $row['timer_total_seconds'] + $elapsed;
// UPDATE … SET timer_started_at = NULL, timer_total_seconds = ? …
```
— `builder-backend/libs/Order.class.php:650`

It returns `session_seconds`, `total_seconds`, and a convenience `total_hours`
(`round($newTotal / 3600, 2)`) (`:665`). The *live* in-progress total is never written by
`stopTimer`; it is computed on read by `getEngineers` (§6). `setEstimatedHours` is unrelated to
the timer — it just writes `orders.estimated_hours` and fires `OdooMig::onEstimatedHoursSet`
(`:690`).

---

## 9. Photo upload

`uploadPhotos(orderId, engineerId, updateId, photosData, s3)`
(`builder-backend/libs/Order.class.php:533`) accepts a normalised array of
`{ data, caption, stage_label }`. The `jobs.php` router does the normalisation, supporting two
transports:

- **JSON base64** — `photos: [{ data: 'data:image/...', caption, stage_label }]`
  (`builder-backend/api/v1/jobs.php:141`).
- **Multipart** — `$_FILES['photos']`, single or multiple, with `image/*` MIME and
  `is_uploaded_file` checks; the temp path is passed as `data` because `S3Bucket::uploadData`
  accepts a local path as well as a base64 string
  (`builder-backend/api/v1/jobs.php:154`, `builder-backend/libs/S3Bucket.php:125`).

The class re-verifies the engineer is assigned, then for each photo uploads to the S3 folder
`job-photos/{orderId}` and inserts an `order_photos` row tying the photo to the order, the
update, and the uploader (`builder-backend/libs/Order.class.php:557`, `:567`). A per-photo
failure is collected into an `errors` array rather than aborting the batch (`:560`). If any
photo succeeded *and* an `updateId` was given, it fires `OdooMig::onPhotosUploaded` (`:582`).
S3 mechanics are detailed in [Chapter 14](14-chapter-integrations.md).

---

## 10. Runbook — Trace an order from creation to completion in code

> **Runbook:** Follow one order's full lifecycle through the source, with the exact method-call
> path and `file:line` anchors. Useful when debugging a stuck order or onboarding to the
> pipeline.

1. **Create.** Client POSTs `orders.php?task=create`
   (`builder-backend/api/v1/orders.php:47`) → `Order::createOrder`
   (`builder-backend/libs/Order.class.php:42`). Confirm: a row in `orders` with
   `status='quote'`, populated `order_ref`/`job_ref` (`:72`), `stage_id` = position-1 stage
   (`:88`), and one `order_components` row per distinct light/upfit (`seedComponents`, `:778`).
   Odoo lead created via `onOrderCreated` (`:104`).

2. **(Optional) edit the config.** `orders.php?task=update_config` (`:92`) →
   `Order::updateConfig` (`builder-backend/libs/Order.class.php:192`). Allowed only while
   `quote`/`in_progress` (`:207`). `mergeComponents` reconciles the checklist while preserving
   statuses (`:815`).

3. **Appear on the workboard.** Engineer GETs `jobs.php?task=available` (`:51`) →
   `Order::getAvailableJobs` (`builder-backend/libs/Order.class.php:270`). The order shows
   because `status='quote'` and `primary_engineer_id IS NULL`.

4. **Claim.** `jobs.php?task=claim` (`builder-backend/api/v1/jobs.php:82`) → `Order::claimJob`
   (`builder-backend/libs/Order.class.php:317`). Confirm: `status='in_progress'`,
   `primary_engineer_id` set, an `order_engineers` row with `is_primary=1` (`:336`, `:346`),
   Odoo `onStatusChange('quote','in_progress')` (`:356`).

5. **(Optional) add a collaborator.** `jobs.php?task=assign_engineer` (`:95`) →
   `Order::assignEngineer` (`builder-backend/libs/Order.class.php:374`) inserts an
   `is_primary=0` row.

6. **Start the clock.** `jobs.php?task=start_timer` (`:196`) → `Order::startTimer`
   (`builder-backend/libs/Order.class.php:604`) stamps `timer_started_at`. Live total now
   ticks in `getEngineers` reads (`:964`).

7. **Log progress (repeat).** `jobs.php?task=submit_update` (`:109`) → `Order::submitUpdate`
   (`builder-backend/libs/Order.class.php:415`). Each call: writes component statuses (`:446`),
   snapshots them onto an `order_updates` row (`:459`, `:466`), fires `onEngineerUpdate`
   (`:477`), advances `progress`/`stage_id` (`:509`). Optionally upload photos via
   `jobs.php?task=upload_photos` (`:130`) → `Order::uploadPhotos` (`:533`).

8. **Stop the clock.** `jobs.php?task=stop_timer` (`:209`) → `Order::stopTimer`
   (`builder-backend/libs/Order.class.php:632`) folds the session into `timer_total_seconds`.

9. **Complete.** On the final `submit_update`, pass the final stage's `stage_id` with
   `progress=100`. The auto-complete branch sets `status='completed'`
   (`builder-backend/libs/Order.class.php:493`). Alternatively an admin forces it via
   `orders.php?task=set_status` (`:133`) → `Order::setStatus`
   (`builder-backend/libs/Order.class.php:708`), which fires `onStatusChange`.

10. **Verify the read.** GET `jobs.php?task=detail` or `orders.php?task=detail` →
    `Order::getOrderById` (`builder-backend/libs/Order.class.php:148`). Confirm `status`,
    component statuses, the update timeline with snapshots and photos, and engineer
    `live_total_seconds`.

> **Note — cancellation off-ramp.** At any point while still `quote`, the customer can
> `orders.php?task=cancel` (`:120`) → `Order::cancelOrder`
> (`builder-backend/libs/Order.class.php:227`), which sets `status='cancelled'` and fires
> `onStatusChange('quote','cancelled')`. After claim (`in_progress`), customer cancel is
> rejected (`:242`); only an admin `setStatus` can cancel.

---

## See also
**Why this exists →** [Chapter 02 — Business Logic & Workflow Flows](02-chapter-business-logic-and-workflow-flows.md) — the plain-language business rules these methods implement.

- [Chapter 09 — Backend Architecture & API Reference](09-chapter-backend-architecture-and-api-reference.md) — the `?task=` routing, auth guard, and `Output` response envelope used by both endpoints.
- [Chapter 12 — Data Model & Database](12-chapter-data-model-and-database.md) — the `orders`, `order_components`, `order_updates`, `order_photos`, `order_engineers`, and `stages` tables touched here.
- [Chapter 14 — Integrations](14-chapter-integrations.md) — the `OdooMig` CRM sync trigger points and the S3 photo upload path.
- [Chapter 16 — Roadmap, Known Gaps & Glossary](16-chapter-roadmap-known-gaps-and-glossary.md) — non-transactional transitions, the `awaiting_parts` dead-ends, and the auto-complete Odoo gap noted here.
