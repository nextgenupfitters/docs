# Chapter 16 — Roadmap, Known Gaps & Glossary

> This chapter is the honest state-of-the-system register for the NextGen Upfitters platform — every known gap, half-built feature, code/behaviour inconsistency, and piece of leftover debug code identified across the platform — followed by the consolidated glossary shared by both Parts.

**Audience:** Everyone — owners and product staff (for the roadmap and glossary), engineers (for the gap locations and recommendations).
**Prerequisites:** None. Read alongside [Chapter 00 — Executive Overview](00-chapter-executive-overview.md) for context.
**In this chapter:**
- How to read the gaps register
- The Known-Gaps Register, grouped by category (Security & Hardening; Incomplete / Demo Features; Code & Doc Drift; Data & Schema; Performance & Hygiene)
- A prioritized "what to fix first" summary
- The master glossary of domain and technical terms

---

## 1. How to read this chapter

This is a **reference** chapter, not a tutorial. The register below is a factual inventory of where the implemented system diverges from an idealized production system, captured as the rest of the documentation was written and verified against current source. Each item is stated plainly: what it is, what it affects, where it lives, and a recommended action. None of these items necessarily block the platform from working today — many are demo-stage shortcuts or hygiene debt — but each is something an incoming team should know before they extend or harden the system.

Because this chapter exists to point maintainers at concrete code, it cites file locations (frontend as `src/…`, backend as `builder-backend/…`). Line numbers drift as code moves; treat them as starting points, not guarantees.

> **Note:** "Demo" below means a surface that *looks* complete in the UI but is wired to sample data or a fixed asset rather than the live backend. It is not a defect — it is a deliberate staging shortcut — but it must not be mistaken for finished behavior.

---

## 2. Known-Gaps Register

### 2.1 Security & Hardening

These items concern authentication, authorization, transport, and secret handling. See [Chapter 13 — Authentication & Authorization](13-chapter-authentication-and-authorization.md) for the full auth model.

| Item | Impact | Location | Recommendation |
|------|--------|----------|----------------|
| **Self-assignable role at signup** | A client can send `role: "engineer"` or `role: "admin"` in the signup payload and be created with elevated privileges. The signup task reads the role from JSON input, and `signup()` accepts any value in `['user','engineer','admin']`. | `builder-backend/api/v1/auth.php:34`; `builder-backend/libs/User.class.php:67` | Ignore client-supplied role on public signup; always create as `user`. Promote to engineer/admin only via an admin-only path (see the promote runbook in Ch 13). |
| **JWT secret falls back to a literal** | If `JWT_SECRET` is unset in the environment, signing uses the literal string `change_me_in_env`, making tokens forgeable. | `builder-backend/libs/User.class.php:33` | Fail fast (throw on startup) when `JWT_SECRET` is missing or equals the placeholder. Rotate the secret and re-issue tokens. |
| **Edge middleware checks cookie presence only** | The Next.js middleware gates protected routes on the *presence* of the `ng_auth` cookie — it does not verify the JWT signature, expiry, or role. A customer can navigate to `/engineer` or `/dashboard` UI; only the API rejects unauthorized *actions*. | `src/middleware.ts:44` (presence check; `jwtVerify` is commented out at `:40`) | Add signature/expiry verification at the edge (`jose.jwtVerify`) and role-based route segregation so UI surfaces match API permissions. |
| **Token is script-readable** | The `ng_auth` cookie and the localStorage token are both readable by client JavaScript (not `HttpOnly`), widening the blast radius of any XSS. | `src/context/AuthContext.tsx` (token persisted to both stores) | Move the auth token to an `HttpOnly`, `Secure`, `SameSite` cookie; keep only non-sensitive profile data in JS-readable storage. |
| **Wide-open CORS with credentials** | The backend sends `Access-Control-Allow-Origin: *` together with `Access-Control-Allow-Credentials: true`. | `builder-backend/init.php:62`, `builder-backend/init.php:65` | Restrict `Allow-Origin` to the known frontend origin(s); never pair `*` with credentialed requests. |
| **Password-reset confirm is incomplete** | The reset request stores a hashed token and sends email via PHP's error-suppressed `@mail()`; there is a `TODO` to move to a real provider, and no frontend confirm page completes the flow. A `dev_token` is echoed in the response when `ENV !== 'PROD'`. | `builder-backend/libs/User.class.php:273`, `:277`, `:509`, `:510` | Build the confirm page; switch to a real mail provider (SES/Postmark/PHPMailer); confirm the `dev_token` echo is disabled in PROD. |

### 2.2 Incomplete / Demo Features

Surfaces that are present in the UI but not yet wired end-to-end to live data or full behavior. See [Chapter 03 — The Configurator Experience](03-chapter-the-configurator-experience.md) for the user-facing view.

| Item | Impact | Location | Recommendation |
|------|--------|----------|----------------|
| **RFP generation is a front-end demo** | The RFP flow runs a timed 20-step animation and downloads a **fixed sample PDF** that is not generated from the user's selections; Share/Publish show "coming soon". | `src/app/page.tsx` (landing/RFP flow) | Replace the canned PDF with a server-rendered document built from the saved configuration; wire Share/Publish or hide them. |
| **`applyPreset` is a stub** | `BuilderManager.applyPreset` clears existing lights and logs intent but installs nothing (`// TODO: Implement full preset application`). The separate "Quick Start Presets" apply in `PresetSelector` is not wired. The working build path is the top-right **Build** selector. | `src/lib/builder/BuilderManager.ts:668` | Implement preset light installation (mirror `applyConfiguration`'s install loop), then wire `PresetSelector`. Until then, document the Build selector as the only build path. |
| **Several API client functions are still mocked** | `fetchDashboardStats`, `fetchFleet`, `fetchActivity`, `exportOrderPdf`, and `updateProfile` return mock/placeholder data; the real calls are present only as commented `TODO`s. | `src/lib/api.ts:494`, `:504`, `:519`, `:535`, `:541` | Wire each to its backend endpoint as those endpoints land; remove the mock returns. |
| **3D builder catalog is mock-served** | The entire builder catalog (vehicles, lights, upfits, backgrounds, presets) comes from the mock API, not the backend. | `src/lib/api/mockApi.ts` | Move the catalog behind real endpoints; keep the mock as an offline fallback. |
| **Admin engineer leaderboard not rendered** | The backend computes an engineer leaderboard, but the dashboard does not display it. | `builder-backend/libs/Dashboard.class.php` (computed); dashboard UI (not rendered) | Add the leaderboard widget to the admin dashboard. |
| **Inert job-detail status chips** | Per-component status chips on the job-detail view are display-only; the update form is the only write path for component status. | `src/app/(dashboard)/engineer/[jobId]/page.tsx` | Either make the chips actionable or label them clearly as read-only. |
| **Procedural lights never flash** | Procedural lights bypass `enhanceLightModelWithConfig` and are not registered with the animation system, so they render but never animate. | `src/lib/builder/BuilderManager.ts` (procedural branch in `addLight`); `src/lib/three/proceduralLights.ts` | Register procedural LEDs with the animation system, or document procedural lights as static. |
| **Pursuit pattern sweep not implemented** | Pursuit pattern steps 7 and 8 are identical, so the directional traffic-advisor sweep does not actually sweep. | `src/lib/three/LightAnimationSystem.ts` (Pursuit pattern steps) | Differentiate steps 7/8 to produce the intended directional sweep. |
| **Model year is a label only** | The Start Wizard's model-year selector is cosmetic; the loaded 3D model does not vary by year. | `src/app/page.tsx` (Start Wizard) | Map year to distinct GLB assets, or note in the UI that the model is representative. |

### 2.3 Code & Doc Drift

Places where a comment, docblock, or prior document describes behavior that differs from the code. The code is canonical; these are the deltas to reconcile. See [Chapter 09 — Backend Architecture & API Reference](09-chapter-backend-architecture-and-api-reference.md) and [Chapter 11 — Order & Job Lifecycle (Technical)](11-chapter-order-and-job-lifecycle-technical.md).

| Item | Impact | Location | Recommendation |
|------|--------|----------|----------------|
| **`config_json` vs `upfitter_config`** | The `update_config` endpoint reads the JSON key **`config_json`** from the request, while the create endpoint, the DB column, and the orders docblock all use **`upfitter_config`** — an inconsistent field name across the order API. The orders docblock also omits the admin `set_status` task that the code implements. | Endpoint key: `builder-backend/api/v1/orders.php:94`; column/create: `builder-backend/libs/Order.class.php:66`, `:214`; `set_status` task: `builder-backend/api/v1/orders.php:133` | Standardize on one field name across create/update; add `set_status` to the docblock. |
| **`updateConfig` "quote only" is wrong** | The `updateConfig` docblock says config may be edited "only while status = quote", but the guard allows both **`quote` and `in_progress`**. | `builder-backend/libs/Order.class.php:190` (docblock) vs `:207` (guard) | Fix the docblock to reflect quote *and* in-progress. |
| **Auto-completion fires no discrete status event** | In `submitUpdate`, auto-completion fires `onEngineerUpdate` *before* flipping the order to `completed`, and never fires a discrete `onStatusChange`. Completion therefore reaches Odoo as chatter, not as a status-change event. | `builder-backend/libs/Order.class.php:477` (`onEngineerUpdate`), surrounding auto-complete block (`:492` onward) | Emit a discrete `onStatusChange(... ,'completed')` on auto-completion so downstream CRM state stays accurate. |

### 2.4 Data & Schema

The database is the authoritative schema; these notes capture where that authority is fragile or where columns/tables are not what they appear. See [Chapter 12 — Data Model & Database](12-chapter-data-model-and-database.md).

| Item | Impact | Location | Recommendation |
|------|--------|----------|----------------|
| **No migrations or DDL exist** *(top priority)* | There is no checked-in schema definition anywhere — the live database is the only authoritative source of truth. A lost or corrupted DB cannot be rebuilt from the repo. | Repo-wide (absence); cross-link [Chapter 12](12-chapter-data-model-and-database.md) | Capture a checked-in schema dump / migration baseline immediately, then adopt a migration tool going forward. |
| **Lead-sync tables are a separate subsystem** | `odoo_sync_log`, `odoo_sync_errors`, and `opportunities_qualified` belong to a separate batch lead-sync subsystem, externally populated — they are *not* part of the order flow. | `builder-backend/libs/Odoo.class.php` | Document these as out-of-band; do not couple order logic to them. |
| **`orders.admin_notes` is never written** | The UI reads `admin_notes`, but no code path writes it. | `orders` table; read in UI, no writer in `builder-backend/libs/Order.class.php` | Add a write path (admin notes form) or remove the read. |
| **`users.status` only ever set to `active`** | Login rejects any non-`active` user, implying a `suspended` state, but no code ever writes a non-`active` status. | `builder-backend/libs/User.class.php:132`, `:212`, `:394` (reject non-active); no writer of other values | Add an admin suspend path that sets the status, or document `status` as effectively binary today. |
| **Implied unique key & unseeded stages** | `order_engineers` relies on an *implied* `UNIQUE(order_id, user_id)` for its `INSERT IGNORE` to be correct; the `stages` table is never seeded by code, yet orders need a stage at `position = 1` to exist. | `builder-backend/libs/Order.class.php` (engineer assign; stage references) | Add the unique constraint explicitly; seed `stages` in the schema baseline. |
| **Customer role is internally `user`** | The customer actor is named `user` in code and data, not `customer`. | `builder-backend/libs/User.class.php:67` (role allow-list) | Keep the mapping documented (see glossary) to avoid confusion across docs and code. |

### 2.5 Performance & Code Hygiene

Non-blocking inefficiencies, leftover debug code, and asset/config cleanup.

| Item | Impact | Location | Recommendation |
|------|--------|----------|----------------|
| **Light-mapping fetched on every call** | `getLightModelMapping` re-fetches and re-parses `light-models.json` on every invocation (no memoization), adding latency per light install. | `src/lib/config/configLoader.ts:59` → `:26` | Memoize the parsed mapping after the first load. |
| **`anchorId` field ignored at runtime** | Inside vehicle configs the mount `anchorId` field is ignored — the JSON map *key* is the real anchor id. Several Ford Explorer mounts duplicate `"anchorId": "ATTACH_GRILLE"`. | `public/assets/configs/ford-explorer-2025.json` | Remove the redundant `anchorId` field or align it with the key to avoid confusion. |
| **Presets authored against one vehicle** | Build presets in `upfitbuilds.json` are authored against the Ford Explorer anchor set and silently drop unresolved entries, producing **partial builds** on other vehicles. | `public/assets/configs/upfitbuilds.json` | Define per-vehicle anchor mappings or warn/skip visibly when an anchor is missing. |
| **PDOClass swallows exceptions** | `PDOClass` catches `PDOException` and returns `false`/`null`/`[]`, so callers cannot tell "no rows" from "query failed"; a connection failure calls `die()` *outside* the JSON envelope, breaking the API contract. | `builder-backend/libs/PDOClass.class.php` | Surface query errors distinctly; convert connection failure into a JSON error response. |
| **Inconsistent response shapes** | `Output::json` passthrough lacks the `status`/`code` fields that `success`/`error` add; `dashboard.php` uses a custom auth-failure shape. | `builder-backend/libs/Output.class.php`; `builder-backend/api/v1/dashboard.php` | Standardize all responses on one envelope. |
| **Leftover debug code** | `console.log` instrumentation remains in `lightEnhancer.ts`, `LightAnimationSystem.ts`, and across `BuilderManager`/`BuilderContext`/`BuilderTopBar`/`BuilderCanvas`; a commented `debugger` and a material-inspection `console.log` block sit in `BuilderManager.addLight`; commented `debugger`s in `api.ts` and `LoadOrderDialog.tsx`. Asset-folder leftovers exist (`.bak`, `*old.glb`, `morning.bk.hdr`, `index.html`). | `src/lib/three/lightEnhancer.ts:33`+; `src/lib/three/LightAnimationSystem.ts:98`+; `src/lib/builder/BuilderManager.ts:375`, `:379`; `src/lib/api.ts:250`; `src/components/builder/LoadOrderDialog.tsx:128`, `:243`; `public/assets/**` | Strip debug logging behind a debug flag or remove; delete stray asset files. |
| **Unused secrets and helpers** | `.env` carries unused keys (`OPENROUTER_API_KEY`, `XAI_API_KEY`, `SAMGOV_API_KEY`) tied to the unfinished RFP/proposal flow; `S3Bucket` carries unused watermark/presign helpers copied from another app. | `builder-backend/.env`; `builder-backend/libs/S3Bucket.php` | Remove unused keys/helpers once the RFP flow's design is final. |

---

## 3. Priority summary

Not all gaps carry equal weight. If an incoming team can address only a handful first, address these:

1. **Capture a schema baseline** (§2.4) — the absence of any DDL is the single largest operational risk; the live DB is the only copy of the schema.
2. **Lock down signup role and the JWT secret** (§2.1) — both are privilege-escalation paths that are trivial to close.
3. **Harden the edge and CORS** (§2.1) — verify the JWT at the edge and restrict CORS so UI and transport match the API's intent.
4. Everything else (demo features, drift, hygiene) is important for completeness and maintainability but is non-urgent relative to the above.

> **Warning:** The security items in §2.1 are listed factually for handover. They should be treated as the first hardening work before any production exposure beyond a controlled demo.

---

## 4. Master Glossary

Alphabetized definitions of the domain and technical terms used across this documentation set. Each entry gives a one-line definition and the chapter where it is detailed.

| Term | Definition | Detailed in |
|------|-----------|-------------|
| **Anchor / Mount** | An empty positioned node on a vehicle (roof, grille, mirror, bumper, etc.) that a light or upfit snaps onto, inheriting its transform. Defined in the vehicle config JSON; the map *key* is the real anchor id. | [Ch 06](06-chapter-3d-builder-engine.md), [Ch 08](08-chapter-assets-and-configuration.md) |
| **Build & Tier** | A named, opinionated package of lights/upfits ("Build") at a quality/price level ("Tier"), selectable from the builder's top-right Build selector — the working preset path today. | [Ch 03](03-chapter-the-configurator-experience.md), [Ch 08](08-chapter-assets-and-configuration.md) |
| **Code 3** | An emergency flash pattern — full, attention-maximizing alternation used while responding. | [Ch 07](07-chapter-light-system-and-flash-patterns.md) |
| **Collaborator (engineer)** | An engineer assigned to a job who is *not* its primary owner; can log updates but does not hold primary responsibility. | [Ch 01](01-chapter-actors-roles-and-permissions.md), [Ch 11](11-chapter-order-and-job-lifecycle-technical.md) |
| **Component** | A single installable item on an order (a light or upfit), seeded from the 3D configuration and tracked through its own status lifecycle. | [Ch 02](02-chapter-business-logic-and-workflow-flows.md), [Ch 12](12-chapter-data-model-and-database.md) |
| **Component status** | The lifecycle state of a component: typically `pending` → `in_progress` → `installed` (or `issue`). | [Ch 02](02-chapter-business-logic-and-workflow-flows.md) |
| **Cruise** | An emergency flash pattern — low-key running mode for non-emergency visibility. | [Ch 07](07-chapter-light-system-and-flash-patterns.md) |
| **Emissive LED** | A glowing lens material on a light mesh, driven by an emissive-intensity configuration so it reads as an illuminated LED and can be animated by flash patterns. | [Ch 06](06-chapter-3d-builder-engine.md), [Ch 07](07-chapter-light-system-and-flash-patterns.md) |
| **Flash Pattern** | A timed sequence that animates the emissive LEDs of installed lights. The four patterns are **Cruise**, **Code 3**, **Pursuit**, and **Scene**. | [Ch 07](07-chapter-light-system-and-flash-patterns.md) |
| **Frontend repo** | The Next.js / React / Three.js application; the customer- and staff-facing UI and the 3D configurator. Referenced as `src/…`. | [Ch 05](05-chapter-system-architecture.md), [Ch 10](10-chapter-frontend-application-and-routing.md) |
| **Backend repo** | The vanilla-PHP REST API, MySQL, JWT auth, S3 uploads, and Odoo sync. Referenced as `builder-backend/…`. | [Ch 05](05-chapter-system-architecture.md), [Ch 09](09-chapter-backend-architecture-and-api-reference.md) |
| **GLB** | The binary glTF 3D model format used for vehicles, lights, upfits, and environments under `public/assets/`. | [Ch 06](06-chapter-3d-builder-engine.md), [Ch 08](08-chapter-assets-and-configuration.md) |
| **HDRI** | A high-dynamic-range environment image used as scene lighting/background to represent time of day (e.g. noon, dusk). | [Ch 06](06-chapter-3d-builder-engine.md), [Ch 08](08-chapter-assets-and-configuration.md) |
| **Job** | An order viewed from the engineering side — the work of building the configured vehicle, with claim/assign, progress updates, photos, and time tracking. | [Ch 02](02-chapter-business-logic-and-workflow-flows.md), [Ch 11](11-chapter-order-and-job-lifecycle-technical.md) |
| **JWT** | The JSON Web Token issued at login, carrying user id and role; stored client-side and forwarded on API calls. The signing secret must be set in the environment (see §2.1). | [Ch 13](13-chapter-authentication-and-authorization.md) |
| **Odoo** | The external CRM the backend syncs to (fire-and-forget) for leads and order events. A separate batch lead-sync subsystem also exists (see §2.4). | [Ch 14](14-chapter-integrations.md) |
| **Order** | A customer's submitted vehicle configuration plus its lifecycle state, components, and quote. Stored with its 3D config blob. | [Ch 02](02-chapter-business-logic-and-workflow-flows.md), [Ch 11](11-chapter-order-and-job-lifecycle-technical.md) |
| **Order status** | The lifecycle state of an order: `quote` → `in_progress` → `completed`, or `cancelled`. Config edits are allowed in `quote` and `in_progress` (see §2.3). | [Ch 02](02-chapter-business-logic-and-workflow-flows.md), [Ch 11](11-chapter-order-and-job-lifecycle-technical.md) |
| **Preset** | A saved bundle of light selections intended for one-click application. The `applyPreset` path is currently a stub (see §2.2); use the Build selector. | [Ch 03](03-chapter-the-configurator-experience.md) |
| **Primary Engineer** | The engineer who owns a job (typically the one who claimed it); distinct from a Collaborator. | [Ch 01](01-chapter-actors-roles-and-permissions.md), [Ch 11](11-chapter-order-and-job-lifecycle-technical.md) |
| **Pursuit** | An emergency flash pattern intended to include a directional traffic-advisor sweep (the sweep is not yet fully implemented — see §2.2). | [Ch 07](07-chapter-light-system-and-flash-patterns.md) |
| **RFP** | Request for Proposal — a generated procurement document. The current RFP flow is a front-end demo with a fixed sample PDF (see §2.2). | [Ch 03](03-chapter-the-configurator-experience.md) |
| **Role** | One of three values: `user` (the **customer** — note the internal name is `user`, not `customer`), `engineer`, and `admin`. | [Ch 01](01-chapter-actors-roles-and-permissions.md), [Ch 13](13-chapter-authentication-and-authorization.md) |
| **Scene** | An emergency flash pattern — steady worklight/floodlight mode for illuminating a work area. | [Ch 07](07-chapter-light-system-and-flash-patterns.md) |
| **Stage** | A named step in the build pipeline; orders progress through ordered stages (the `stages` table needs a `position = 1` row to exist — see §2.4). | [Ch 02](02-chapter-business-logic-and-workflow-flows.md), [Ch 12](12-chapter-data-model-and-database.md) |
| **Upfit** | Emergency equipment installed on a vehicle beyond lighting (consoles, partitions, mounts, etc.); also the general term for the whole build-out. | [Ch 03](03-chapter-the-configurator-experience.md), [Ch 06](06-chapter-3d-builder-engine.md) |
| **Upfitter** | The business/operator that performs the upfit; "NextGen Upfitters" is the platform serving them and their agency customers. | [Ch 00](00-chapter-executive-overview.md) |
| **Zone** | A logical grouping of LEDs (e.g. left/right, front/rear) that a flash pattern addresses as a unit. | [Ch 07](07-chapter-light-system-and-flash-patterns.md) |

---

## See also
This chapter is read alongside [Chapter 00 — Executive Overview](00-chapter-executive-overview.md) — the same state-of-the-system, framed for newcomers.

- [Chapter 12 — Data Model & Database](12-chapter-data-model-and-database.md) — the missing schema baseline and data-model gaps recorded in §2.4.
- [Chapter 13 — Authentication & Authorization](13-chapter-authentication-and-authorization.md) — the auth model behind the security gaps in §2.1.
- [Chapter 09 — Backend Architecture & API Reference](09-chapter-backend-architecture-and-api-reference.md) — the response-envelope and field-name drift in §2.3 / §2.5.
- [Chapter 11 — Order & Job Lifecycle (Technical)](11-chapter-order-and-job-lifecycle-technical.md) — the auto-completion event gap in §2.3.
