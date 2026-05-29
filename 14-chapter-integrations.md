# Chapter 14 — Integrations

> This chapter documents how NextGen Upfitters talks to the outside world: the Odoo CRM
> sync that mirrors every order into a sales pipeline, the S3/Backblaze object store that
> holds job photos and screenshots, Google sign-in, and outbound email. It covers how each
> integration is configured, where it is triggered, how it fails, and how to operate it.

**Audience:** Backend engineers and operations staff.
**Prerequisites:** [Chapter 09 — Backend Architecture & API Reference](09-chapter-backend-architecture-and-api-reference.md);
[Chapter 11 — Order & Job Lifecycle (Technical)](11-chapter-order-and-job-lifecycle-technical.md).
Familiarity with the order lifecycle helps, since most integration triggers hang off it.
**In this chapter:**
- Integration inventory and configuration (env-var names)
- Odoo CRM sync — fire-and-forget design, trigger points, XML-RPC transport, audit logging
- S3 / Backblaze file upload — `uploadData`, MIME detection, folder layout
- Google OAuth login and outbound email
- Runbooks: rotate S3 / Odoo credentials; diagnose a failed CRM sync

---

## 1. Integration inventory

The backend wires four external integrations. Three are loaded as global instances or
constructed on demand from `init.php` (`builder-backend/init.php:29`, `:31`, `:37`); all
configuration arrives through environment variables loaded once via the Dotenv library
(`builder-backend/init.php:17`).

| Integration | Purpose | Transport | Source class |
|-------------|---------|-----------|--------------|
| **Odoo CRM** | Mirror every order into a `crm.lead`; log engineer updates, status changes, photos | XML-RPC over HTTPS | `libs/OdooMig.class.php`, `libs/OdooXmlRpcClient.class.php` |
| **S3 / Backblaze B2** | Store job photos (and any uploaded media) in object storage | AWS SDK for PHP (`aws/aws-sdk-php`) | `libs/S3Bucket.php` |
| **Google OAuth** | Sign in / auto-register users from a Google ID token | HTTPS to Google's tokeninfo endpoint | `libs/User.class.php` |
| **Email** | Password-reset link delivery | PHP `mail()` (interim) | `libs/User.class.php` |

> **Note:** The AWS SDK is pinned at `aws/aws-sdk-php` `3.368.0.0` in `composer.json`
> (`builder-backend/composer.json:18`) and autoloaded via Composer
> (`builder-backend/init.php:11`). The Odoo XML-RPC client deliberately has **no** external
> dependency — it builds and parses XML-RPC by hand with cURL so it runs on any PHP version
> (`libs/OdooXmlRpcClient.class.php:6`).

### 1.1 Configuration (environment variables)

All secrets and endpoints come from the environment. The table lists the variable **names**
and their role — never store real values in documentation or source control. The loader reads
`.env` from a `not_accessible` directory one level above the app root when present, falling
back to the app directory otherwise (`builder-backend/init.php:13`).

| Env var | Integration | Purpose |
|---------|-------------|---------|
| `DB_HOST`, `DB_USER`, `DB_PASS`, `DB_DATABASE` | (core) | MySQL connection; integrations read/write the `orders`, `order_updates`, `order_photos`, `users` tables |
| `JWT_SECRET` | (core auth) | Signs/verifies session JWTs (see [Chapter 13](13-chapter-authentication-and-authorization.md)) |
| `ENV` | (core) | `PROD` vs. non-prod; gates error display and the dev-only reset-token echo (`init.php:43`, `User.class.php:277`) |
| `APP_WEBSITE` | Email | Base URL used to build the password-reset link (`User.class.php:498`) |
| `GOOGLE_CLIENT_ID` | Google OAuth | Expected `aud` claim; tokens for other audiences are rejected (`User.class.php:468`, `:485`) |
| `ODOO_URL` | Odoo | Base Odoo instance URL; XML-RPC endpoints are derived from it (`OdooMig.class.php:62`) |
| `ODOO_DB` | Odoo | Odoo database name (`OdooMig.class.php:63`) |
| `ODOO_USERNAME` | Odoo | API user login (`OdooMig.class.php:64`) |
| `ODOO_PASSWORD` | Odoo | API user password / API key (`OdooMig.class.php:65`) |
| `ODOO_STAGE_NEW_QUOTE`, `ODOO_STAGE_DESIGN`, `ODOO_STAGE_IN_PROGRESS`, `ODOO_STAGE_AWAITING`, `ODOO_STAGE_WON` | Odoo | CRM pipeline stage IDs mapped from order status (`OdooMig.class.php:73`) |
| `BUCKET` | S3 | Default bucket name when none is passed to the constructor (`S3Bucket.php:20`) |
| `BUCKET_REGION`, `BUCKET_ID`, `BUCKET_IK` | S3 (AWS) | AWS region, access key ID, secret key (`S3Bucket.php:42`) |
| `B2_BUCKET_REGION`, `B2_BUCKET_ID`, `B2_BUCKET_IK` | S3 (Backblaze) | Region, key ID, secret used only when the constructor is asked for provider `b2` (`S3Bucket.php:25`) |

> **Warning:** `ODOO_URL`, `ODOO_DB`, `ODOO_USERNAME`, and `ODOO_PASSWORD` are mandatory:
> `OdooMig`'s constructor **throws** if any is empty (`OdooMig.class.php:67`). Because every
> trigger site wraps construction in `try/catch` (§2.1), a missing Odoo config does not break
> orders — it silently disables the sync and logs the failure. If Odoo sync appears dead,
> check these first.

> **Note:** The `.env` also contains `OPENROUTER_API_KEY`, `XAI_API_KEY`, and `SAMGOV_API_KEY`.
> These are not referenced by any integration class documented here; they relate to the
> half-built RFP/proposal generation flow and are deferred to
> [Chapter 16](16-chapter-roadmap-known-gaps-and-glossary.md).

---

## 2. Odoo CRM sync

`OdooMig` mirrors the platform's order lifecycle into an Odoo CRM pipeline. Each order becomes
a `crm.lead`; engineer updates, status changes, and photos become chatter log notes on that
lead; completion moves the lead to **Won**. The class header documents the intended
responsibilities and `.env` setup inline (`OdooMig.class.php:5`).

### 2.1 Fire-and-forget design

The integration is **non-blocking by contract**. Two layers guarantee a failed Odoo call can
never break the main application flow:

1. **Every public hook is wrapped internally.** Each `on*` method runs its body inside
   `try/catch` and returns a result **array** instead of throwing. On failure it routes
   through `err()`, which logs to the PHP error log and returns
   `['success' => false, 'message' => …]` (`OdooMig.class.php:967`).
2. **Every trigger site is wrapped again.** In `Order.class.php`, each call is itself inside
   `try/catch` so even the constructor throw (missing config) is swallowed and logged. For
   example, after an order insert:

```php
// ── Sync to Odoo (after refs + stage are committed) ───────────────
try {
    $odoo = new OdooMig();
    $odoo->onOrderCreated($id);
} catch (\Exception $e) {
    error_log("[Order::createOrder] OdooMig failed: " . $e->getMessage());
}
```
— `builder-backend/libs/Order.class.php:101`

The cost of this design is that **CRM drift is silent**: a failed sync leaves the order
correct in MySQL but missing or stale in Odoo, surfacing only in the error log. The
`ensureLeadExists` "lazy sync" path (§2.4) partially compensates by retrying lead creation on
the next event.

### 2.2 Trigger points

All triggers fire from `Order.class.php` after the corresponding database write has committed.
The hook resolves (or lazily creates) the Odoo lead, then writes to it.

| Platform event | Trigger site | `OdooMig` method | Odoo effect |
|----------------|--------------|------------------|-------------|
| Order created | `Order.class.php:103` | `onOrderCreated(orderId)` | Create `crm.lead`, store `odoo_lead_id` on the order, post the "Order Received" note (`OdooMig.class.php:99`) |
| Order cancelled (from quote) | `Order.class.php:253` | `onStatusChange(orderId,'quote','cancelled')` | Set `active=false` (Lost) + status-change note (`OdooMig.class.php:175`, `:192`) |
| Job claimed → in progress | `Order.class.php:355` | `onStatusChange(orderId,'quote','in_progress')` | Move lead to In-Progress stage + note (`OdooMig.class.php:184`) |
| Engineer submits update | `Order.class.php:476` | `onEngineerUpdate(orderId,updateId)` | Append formatted update note; if order auto-completed, mark Won (`OdooMig.class.php:138`, `:159`) |
| Photos uploaded | `Order.class.php:584` | `onPhotosUploaded(orderId,updateId)` | Upload each photo as `ir.attachment`, post a photos-only note (`OdooMig.class.php:249`) |
| Estimated hours set | `Order.class.php:696` | `onEstimatedHoursSet(orderId,hours)` | Write custom field `x_studio_estimated_hours` + note (`OdooMig.class.php:218`) |
| Status change (admin / auto) | `Order.class.php:744` | `onStatusChange(orderId,prev,status)` | Map status → stage, write stage, post note (`OdooMig.class.php:175`) |

Order status is mapped to CRM pipeline stage IDs via `stageMap`, built in the constructor from
the `ODOO_STAGE_*` env vars with hard-coded fallbacks (`OdooMig.class.php:79`). Note that new
orders (`quote`) deliberately land in the **Design** stage, and both `completed` and
`cancelled` point at the **Won** stage — `cancelled` is then separately demoted by setting
`active=false`, which moves the lead to Lost (`OdooMig.class.php:80`, `:84`, `:192`).

### 2.3 Order-created → lead creation sequence

```mermaid
sequenceDiagram
    participant Ord as Order::createOrder
    participant Mig as OdooMig
    participant DB as MySQL
    participant Rpc as OdooXmlRpcClient
    participant Odoo as Odoo CRM

    Ord->>Mig: onOrderCreated(orderId)
    Mig->>DB: fetchOrder + fetchUser
    alt order already has odoo_lead_id
        Mig-->>Ord: { success, skipped:true }
    else needs a lead
        Mig->>Rpc: authenticate(db,user,pass)
        Rpc->>Odoo: XML-RPC common/authenticate
        Odoo-->>Rpc: uid
        Mig->>Rpc: execute_kw('crm.lead','create',[leadData])
        Rpc->>Odoo: XML-RPC object/execute_kw
        Odoo-->>Rpc: new leadId
        Mig->>DB: UPDATE orders SET odoo_lead_id = leadId
        Mig->>Rpc: message_post (Order Received note)
        Rpc->>Odoo: log note on lead
        Mig-->>Ord: { success, odoo_lead_id }
    end
```

`createLead` assembles the lead payload — identity, customer contact, pipeline stage, expected
revenue, an HTML description of the full upfitter configuration, and tags — then strips empty
values before the `create` call to avoid Odoo field-type errors (`OdooMig.class.php:301`,
`:347`). It resolves tag names to IDs (creating any that do not exist) via `resolveTagIds`,
which is non-fatal — a tag failure never blocks lead creation (`OdooMig.class.php:761`).

> **Note:** Idempotency is enforced by the stored `odoo_lead_id` on the `orders` row. Both
> `onOrderCreated` and `ensureLeadExists` short-circuit when it is already set
> (`OdooMig.class.php:115`, `:852`), so re-firing a trigger does not create duplicate leads.

### 2.4 Lazy sync — `ensureLeadExists`

Every hook except `onOrderCreated` begins by calling `ensureLeadExists(orderId)`. If the order
already carries an `odoo_lead_id` it returns it immediately; otherwise (initial sync failed, or
the order pre-dates the integration) it attempts to create the lead **now**, persists the new
ID, and returns it — logging each outcome to the error log (`OdooMig.class.php:843`). It
returns `null` only if creation also fails, in which case the calling hook records a skip and
returns gracefully (`OdooMig.class.php:141`).

### 2.5 XML-RPC transport

`OdooXmlRpcClient` is a dependency-free XML-RPC client over cURL. The base URL yields two
endpoints — `/xmlrpc/2/common` for `authenticate` and `/xmlrpc/2/object` for `execute_kw`
(`OdooXmlRpcClient.class.php:17`). Requests are built by hand (`buildXmlRpcRequest`,
`valueToXml`) and responses parsed with `simplexml_load_string`; an XML-RPC `fault` is turned
into a PHP exception (`OdooXmlRpcClient.class.php:167`).

```php
// FIXED: Use CDATA for strings containing HTML tags to preserve HTML
if (preg_match('/<[a-z]+[^>]*>/i', $value)) {
    $xml .= '<string><![CDATA[' . $value . ']]></string>';
} else {
    $xml .= '<string>' . htmlspecialchars($value) . '</string>';
}
```
— `builder-backend/libs/OdooXmlRpcClient.class.php:140`

This branch is load-bearing: the CRM lead description and log notes are rich HTML, so any
string containing tags is wrapped in `CDATA` rather than entity-escaped, ensuring Odoo renders
it as markup. On the `OdooMig` side, `postLogNote` reinforces this by sending
`body_is_html => true` and posting under subtype `mail.mt_note` so notes are **internal** and
do not email Odoo followers (`OdooMig.class.php:731`).

`OdooMig` caches the authenticated `uid` after the first `authenticate` call so a single hook
invocation does not re-authenticate per RPC (`OdooMig.class.php:693`). Transport timeouts are
60s for the RPC call and verified TLS (`OdooXmlRpcClient.class.php:59`).

### 2.6 Audit logging

There is no dedicated audit table; the audit trail is twofold:

- **In Odoo:** every event lands as a chatter log note on the lead — order received, engineer
  updates (with a component-status table), status changes, photo batches, estimated hours
  (`OdooMig.class.php:561`, `:585`, `:663`).
- **In the backend:** every failure or lazy-sync event is written to the PHP error log with an
  `[OdooMig]` prefix via `err()` and `error_log` calls (`OdooMig.class.php:857`, `:874`,
  `:969`). This log is the primary diagnostic surface for sync problems (§6.2).

---

## 3. S3 / Backblaze file upload

`S3Bucket` wraps the AWS SDK's `S3Client` and is the single path for putting binary media into
object storage. A global `$S3Cl` is constructed at bootstrap with no arguments
(`builder-backend/init.php:37`), which defaults the bucket to the `BUCKET` env var and the
provider to AWS (`S3Bucket.php:16`).

### 3.1 Provider selection

The constructor supports two providers. AWS (the default) reads `BUCKET_REGION` / `BUCKET_ID` /
`BUCKET_IK` and builds a standard client (`S3Bucket.php:42`). Passing `'b2'` instead reads the
`B2_BUCKET_*` vars and points the SDK at a Backblaze S3-compatible endpoint with
`use_path_style_endpoint => true` (`S3Bucket.php:24`):

```php
$this->s3 = new S3Client([
    'version'     => 'latest',
    'region'      => $this->BucketRegion,
    'endpoint'    => 'https://' . $this->BucketRegion . '.backblazeb2.com',
    'use_path_style_endpoint' => true,
    'credentials' => [ 'key' => $this->BucketUser, 'secret' => $this->BucketKey ],
]);
```
— `builder-backend/libs/S3Bucket.php:30`

> **Note:** The default `$S3Cl` uses the AWS provider. Backblaze is only selected if a caller
> explicitly constructs `new S3Bucket($bucket, 'b2')`. The photo-upload path uses the global
> AWS instance.

### 3.2 `uploadData` — the upload entry point

`uploadData($fileLocation, $shouldCleanUp, $s3Folder, $target_file_name, $contentType)` accepts
three source shapes and normalizes them to a local file before `putObject`
(`S3Bucket.php:125`):

- **base64 data URI** (`data:image/...;base64,...`) — decoded and written to a temp file under
  `_workspace_/` (`S3Bucket.php:132`).
- **remote URL** — downloaded to a temp file (`S3Bucket.php:150`).
- **local path** — used directly.

The object key is `{s3Folder}/{fileName}`. The filename is the caller-supplied
`target_file_name` if given, otherwise a generated **UUID** with a `.png` extension
(`gen_uuid`, `S3Bucket.php:58`, `:176`). Content type is auto-detected by `getMimeType`, which
prefers PHP's `mime_content_type` on the local file and falls back to an extension lookup table
(`S3Bucket.php:72`, `:185`). Temp files are unlinked when `shouldCleanUp` or the temp flag is
set (`S3Bucket.php:200`). On success it returns `{ success: true, url }`, where the URL is the
SDK's effective URI; on an `AwsException` it returns `{ success: false, error }`
(`S3Bucket.php:204`).

### 3.3 Photo-upload flow

Job photos are uploaded by `Order::uploadPhotos`, which receives the global `S3Bucket` instance
by injection from `jobs.php` (`builder-backend/api/v1/jobs.php:190`). For each photo it builds
the folder `job-photos/{orderId}` from the `s3PhotoFolder` field
(`builder-backend/libs/Order.class.php:21`, `:557`), uploads, then records the returned URL in
`order_photos`. After the batch, it fires the Odoo photo sync (§2.2).

```mermaid
sequenceDiagram
    participant API as jobs.php (upload_photos)
    participant Ord as Order::uploadPhotos
    participant S3 as S3Bucket
    participant Store as S3 / Backblaze
    participant DB as MySQL
    participant Mig as OdooMig

    API->>Ord: uploadPhotos(orderId, engineerId, updateId, photos, $S3Cl)
    Ord->>Ord: verify engineer assigned
    loop each photo
        Ord->>S3: uploadData(source, cleanup=true, "job-photos/{orderId}")
        S3->>Store: putObject(key, ContentType)
        Store-->>S3: effectiveUri
        S3-->>Ord: { success, url }
        Ord->>DB: INSERT order_photos(url, caption, ...)
    end
    Ord->>Mig: onPhotosUploaded(orderId, updateId)
    Mig-->>Ord: (fire-and-forget)
    Ord-->>API: { success, uploaded[] }
```

> **Warning:** The stored photo URL must be reachable for the Odoo photo sync to work.
> `onPhotosUploaded` → `uploadPhotosToOdoo` re-downloads each image from its stored URL with
> `file_get_contents` before re-uploading it to Odoo as an `ir.attachment`
> (`OdooMig.class.php:909`). If the bucket objects are private/not publicly readable, the
> download silently fails and that photo is skipped (logged, non-fatal). A failed individual
> photo never aborts the batch (`OdooMig.class.php:953`).

> **Note:** `S3Bucket` also carries thumbnail, watermark, presigned-URL, list, and delete
> helpers (`S3Bucket.php:245`, `:311`, `:463`) and a hard-coded VideoHQ watermark/fallback
> asset path (`S3Bucket.php:55`, `:322`). These are not used by the upfitting photo flow and
> appear to be carried over from another application; flagged in
> [Chapter 16](16-chapter-roadmap-known-gaps-and-glossary.md).

---

## 4. Google OAuth login

`User::googleLogin($idToken)` accepts a Google **ID token** obtained by the frontend, verifies
it, and finds-or-creates the matching user (`builder-backend/libs/User.class.php:161`).
Verification is delegated to `verifyGoogleToken`, which calls Google's tokeninfo endpoint and
checks the token's audience against `GOOGLE_CLIENT_ID`:

```php
$url = 'https://oauth2.googleapis.com/tokeninfo?id_token=' . urlencode($idToken);
// ...
if (!empty($clientId) && ($payload['aud'] ?? '') !== $clientId) {
    return null;   // token minted for a different app — reject
}
```
— `builder-backend/libs/User.class.php:469`

On a valid token, `googleLogin` reads `sub`, `email`, `name`, `picture`, and name parts from
the payload (`User.class.php:176`). If no user with that email exists it auto-registers one
with role `user` and status `active`, storing `google_id` and `avatar`
(`User.class.php:190`). If the user exists but has no `google_id`, it back-fills `google_id`
and `avatar` (account linking), and rejects login if the account is not `active`
(`User.class.php:203`, `:212`). The session JWT is then issued by the normal auth path —
see [Chapter 13](13-chapter-authentication-and-authorization.md).

> **Warning:** Verification relies on a synchronous call to Google's tokeninfo endpoint with a
> 5-second timeout (`User.class.php:471`). If `GOOGLE_CLIENT_ID` is unset, the audience check
> is skipped (`!empty($clientId)` guard), so the token is accepted as long as Google itself
> reports it valid — set `GOOGLE_CLIENT_ID` in every environment to enforce audience binding.

---

## 5. Email (password reset)

Outbound email currently exists only for password resets and is **interim**.
`User::requestPasswordReset` stores a SHA-256-hashed token with a TTL, invalidates prior open
tokens, then calls `sendPasswordResetEmail` (`builder-backend/libs/User.class.php:240`). The
mailer builds a reset link from `APP_WEBSITE` and sends via PHP's built-in `mail()`:

```php
$resetLink = $baseUrl . '/reset-password?token=' . urlencode($token) . '&email=' . urlencode($email);
// ...
// TODO: replace with PHPMailer / SES / Postmark
@mail($email, $subject, $body);
```
— `builder-backend/libs/User.class.php:499`

> **Warning:** This is explicitly a TODO (`User.class.php:494`, `:509`). PHP `mail()` is
> error-suppressed (`@`), has no SPF/DKIM, retry, or deliverability guarantees, and its return
> value is ignored — a failed send is invisible to the caller. In non-`PROD` environments the
> raw reset token is returned in the API response as `dev_token` to allow testing without a
> working mailer (`User.class.php:277`); confirm `ENV=PROD` in production so this never leaks.
> Migrating to a real provider (PHPMailer / SES / Postmark) is tracked in
> [Chapter 16](16-chapter-roadmap-known-gaps-and-glossary.md).

---

## 6. Runbooks

### 6.1 Runbook — Rotate S3 / Odoo credentials

> **Runbook:** Replace bucket or Odoo API credentials with zero or minimal downtime.

**S3 / Backblaze:**
1. In the cloud console (AWS IAM or Backblaze), create a **new** access key pair for the upload
   user. Do not delete the old one yet.
2. Update the environment file the backend loads — the `not_accessible` directory above the app
   root if present, otherwise the app directory (`init.php:13`). Set `BUCKET_ID` / `BUCKET_IK`
   (AWS) or `B2_BUCKET_ID` / `B2_BUCKET_IK` (Backblaze). Leave `BUCKET` / `*_REGION` unchanged
   unless the bucket itself moved.
3. Reload PHP-FPM / the web server so the new env is read (env is loaded once at bootstrap —
   `init.php:17`; values are read at `S3Bucket` construction — `S3Bucket.php:42`).
4. Smoke-test: submit a job photo as an assigned engineer and confirm a new object appears
   under `job-photos/{orderId}/` and the returned URL loads.
5. Once confirmed, deactivate/delete the old key pair in the console.

**Odoo:**
1. In Odoo, rotate the API user's password / API key (or provision a fresh API user).
2. Update `ODOO_PASSWORD` (and `ODOO_USERNAME` if the user changed) in the env file. If the
   instance moved, update `ODOO_URL` / `ODOO_DB`. Re-confirm the `ODOO_STAGE_*` IDs still match
   the target instance's pipeline (CRM → Configuration → Stages).
3. Reload the web server.
4. Smoke-test: create a test order and confirm a new `crm.lead` appears and the order row gets
   an `odoo_lead_id`. The `uid` is re-authenticated on the next request, so no cache flush is
   needed (`OdooMig.class.php:693`).

> **Warning:** Credentials live in the environment, not in the database or source. Never commit
> them, and never paste real values into documentation — refer to the variable **names** only.

### 6.2 Runbook — Diagnose a failed CRM sync

> **Runbook:** An order is correct in the platform but missing or stale in Odoo.

1. **Confirm the symptom.** Query the order: is `odoo_lead_id` populated?
   - **Null** → initial `onOrderCreated` failed (or never ran). Lazy sync will retry on the
     next event.
   - **Set** → the lead exists; the missing item is a note/stage update from a later hook.
2. **Read the error log.** All failures are prefixed `[OdooMig]` (`OdooMig.class.php:969`) or
   logged at the trigger site as `[Order::createOrder] OdooMig failed: …` and similar
   (`Order.class.php:106`, `:478`, `:587`). Look for the matching order ID and the exception
   message.
3. **Classify the failure:**
   - **"ODOO_URL … must be set"** → missing config; the constructor threw
     (`OdooMig.class.php:67`). Fix the env vars (§1.1) and reload.
   - **"Odoo authentication failed"** → bad `ODOO_USERNAME` / `ODOO_PASSWORD`
     (`OdooMig.class.php:701`). Rotate/repair credentials (§6.1).
   - **"XML-RPC Fault: …" / "XML-RPC HTTP error: …"** → Odoo rejected the call or is
     unreachable (`OdooXmlRpcClient.class.php:73`, `:169`). Check the Odoo instance, network,
     TLS, and that referenced stage IDs / custom fields (e.g. `x_studio_estimated_hours`,
     `OdooMig.class.php:227`) exist in that instance.
   - **"Could not download photo from …"** → the stored S3 URL is not publicly fetchable;
     photo attachment skipped (`OdooMig.class.php:913`). Make the objects readable or adjust
     the photo-fetch path.
4. **Recover.** Trigger any later lifecycle event for the order (e.g. an engineer update or a
   status change). `ensureLeadExists` performs a lazy resync — creating the lead if absent and
   storing the ID — so a transient outage self-heals on the next event
   (`OdooMig.class.php:843`). For a one-off backfill, call the relevant `OdooMig` hook directly
   for the affected order ID.

---

## See also
**Why this exists →** [Chapter 02 — Business Logic & Workflow Flows](02-chapter-business-logic-and-workflow-flows.md) — the order lifecycle and money/quote rules these integrations mirror.

- [Chapter 04 — Tracking, Engineer & Dashboards](04-chapter-tracking-engineer-and-dashboards.md) — the engineer updates and photo uploads that drive the Odoo notes and S3 storage.
- [Chapter 11 — Order & Job Lifecycle (Technical)](11-chapter-order-and-job-lifecycle-technical.md) — the `Order` methods that fire every integration trigger.
- [Chapter 13 — Authentication & Authorization](13-chapter-authentication-and-authorization.md) — Google sign-in, JWT issuance, and password-reset token handling.
- [Chapter 15 — Deployment & Operations](15-chapter-deployment-and-operations.md) — environment-variable management, log locations, and production smoke tests.
- [Chapter 16 — Roadmap, Known Gaps & Glossary](16-chapter-roadmap-known-gaps-and-glossary.md) — the email-provider TODO, leftover VideoHQ S3 helpers, and unused AI keys noted here.
