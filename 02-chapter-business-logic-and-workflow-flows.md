# Chapter 02 — Business Logic & Workflow Flows

> This chapter is the operational heart of Part A: it describes every domain workflow on the platform — from configuring and ordering an upfit, through the engineering build, to delivery — as a plain-language **logic flow**. It is written so that product and operations staff can run and reason about the business without reading code.

**Audience:** Owners, product managers, operations and support staff.
**Prerequisites:** [Chapter 00 — Executive Overview](00-chapter-executive-overview.md); [Chapter 01 — Actors, Roles & Permissions](01-chapter-actors-roles-and-permissions.md). No technical background required.
**In this chapter:**
- The end-to-end order journey (configure → quote → build → track → deliver)
- How an order is created and what a "quote" means
- How the parts list (components) is seeded from a 3D configuration
- The stage pipeline and how progress is tracked
- Engineers claiming and collaborating on jobs
- Progress updates, photos, and time tracking
- The full status model: who can move an order where, and auto-completion
- Cancellation rules, admin overrides, and the cost/money logic

---

## 1. The end-to-end journey

Every order follows one spine: a customer **configures** a vehicle in the 3D builder, the configuration becomes an **order at quote**, an engineer **claims** it and **builds** it while logging progress, the customer **tracks** it, and the order **completes** on delivery. The diagram below is the canonical journey; the rest of the chapter expands each box.

```mermaid
flowchart TD
    A["Customer configures a vehicle<br/>in the 3D builder"] --> B["Submit configuration<br/>as an order"]
    B --> C["Order created at status 'quote'<br/>stage = Order Placed"]
    C --> D["Parts list (components) seeded<br/>from the configuration"]
    D --> E["Job appears in the engineer<br/>'Available Jobs' pool"]
    E --> F["Engineer claims the job<br/>→ status 'in_progress'"]
    F --> G["Engineer builds:<br/>logs updates, sets component<br/>statuses, uploads photos,<br/>tracks time"]
    G --> H{"Final stage reached<br/>AND progress = 100%?"}
    H -->|no| G
    H -->|yes| I["Order auto-completes<br/>→ status 'completed'"]
    G -.->|parts on backorder| J["Admin sets<br/>'awaiting_parts'"]
    J -.-> G
    C -.->|customer changes mind| K["Customer cancels<br/>(quote only) → 'cancelled'"]
    I --> L["Customer sees delivery<br/>in tracking view"]
```

> **Note:** Two paths leave the happy line. A customer may **cancel** while the order is still a quote (before any engineer has committed work), and an admin may park a job on **awaiting_parts** when components are on backorder. Both are detailed in §7 and §8.

---

## 2. Order creation and the meaning of "quote"

An order is the single record that represents both the **customer's purchase** and the **engineer's job** — internally it carries two human-readable references generated from the same underlying record:

| Reference | Audience | Example | Purpose |
|-----------|----------|---------|---------|
| Order reference | Customer | `ORD-0042` | What the customer and sales see and quote against. |
| Job reference | Engineer | `JOB-0042` | What the workshop and engineers see on the workboard. |

Both refs share the same trailing number, so `ORD-0042` and `JOB-0042` are always the same physical job — this is what lets the customer-facing tracking view and the engineer-facing workboard talk about one thing.

### 2.1 What must be supplied to create an order

When a configuration is submitted, the system requires a **name** for the order, a **vehicle**, and an **upfit type**. The following fields are accepted:

| Field | Required | Notes |
|-------|----------|-------|
| Order name | Yes | Free-text label for the order. |
| Vehicle | Yes | The vehicle being upfitted. |
| Upfit type | Yes | The category of work. |
| Unit | No | Fleet unit / vehicle identifier. |
| Agency | No | The customer's agency or department. |
| Subcategory (tier) | No | One of **basic**, **premium**, or **elite**; anything else defaults to **basic**. |
| Cost | No | The quoted price; defaults to `0` if not supplied (see §9). |
| Upfitter configuration | No | The saved 3D configuration; if present, it seeds the parts list (§3). |

### 2.2 The "quote" state

Every new order is created at status **quote** and placed on the first stage of the pipeline, **Order Placed**. "Quote" means the order is *agreed in principle but not yet committed to the workshop*: no engineer has taken ownership, the customer can still freely change the configuration, and the customer can still cancel without consequence. The order only becomes a real, committed build when an engineer claims it (§5).

> **Note:** Creating an order also fires a one-way sync to the external CRM (Odoo) so sales has visibility. This is a background, fire-and-forget step — if the CRM is unavailable the order is still created successfully. CRM behaviour is documented in [Chapter 14 — Integrations](14-chapter-integrations.md).

---

## 3. Component seeding — turning a configuration into a parts list

The 3D configuration the customer builds is not just a picture; it is the **bill of materials** for the build. When an order is created with a configuration attached, the system automatically generates a list of **components** — the line items an engineer will install and tick off.

### 3.1 The seeding rules

| Configuration item | Becomes a component of type | Quantity rule |
|--------------------|-----------------------------|---------------|
| Installed **lights** | `light` | Identical lights are **grouped**: three of the same light bar become one component with quantity 3. |
| Installed **upfits** | `upfit` | Each upfit is its own component with **quantity 1** (these are structural / one-off items). |

Every seeded component starts at status **pending** (nothing installed yet). Each component's display name is derived from its catalog identifier into a readable label — for example `lightbar-top-led` becomes "Lightbar Top Led".

```mermaid
flowchart LR
    Cfg["Saved 3D configuration"] --> L["Installed lights"]
    Cfg --> U["Installed upfits"]
    L --> G["Group identical lights<br/>→ one line per light, qty = count"]
    U --> O["One line per upfit, qty = 1"]
    G --> P["Component list<br/>(all start 'pending')"]
    O --> P
```

### 3.2 Re-seeding when the configuration changes

While an order is still at **quote** *or* **in_progress**, the customer (or an admin acting on their behalf) can update the saved configuration. When that happens the parts list is **reconciled**, not blindly rebuilt:

- Components that **no longer appear** in the configuration are removed.
- Components that are **newly added** are inserted at status **pending**.
- Components that are **unchanged** keep their existing status — so an engineer's progress is never wiped out by a config edit. If only the quantity changed, the quantity is updated and the status is preserved.

> **Warning:** Configuration edits are allowed during **in_progress**, not only at quote. This is intentional (a customer may add a light mid-build), but operations should be aware that a parts list can grow after work has started. The reconciliation preserves engineer-set statuses for items that survive the edit; only genuinely added or removed lines are touched.

---

## 4. The stage pipeline and progress

Beyond the order **status** (§6), every order also sits on a **stage** — a named, ordered milestone in the workshop pipeline. Stages are data-driven and ordered by position; the pipeline shipped with the platform is:

| Position | Stage name | Final stage? | Meaning |
|----------|------------|--------------|---------|
| 1 | Order Placed | No | The order has been created; awaiting an engineer. |
| 2 | In Progress | No | Build work is underway. |
| 3 | Complete | **Yes** | The terminal stage; reaching it at 100% completes the order. |

Two facts matter operationally:

1. **The first stage is the entry point.** Every new order is placed on the position-1 stage (Order Placed).
2. **Exactly one stage is marked "final."** Reaching that stage at 100% progress is what triggers automatic completion (§6.2). The pipeline can be lengthened or renamed without code changes, but the "final" flag is the completion trigger.

A separate **progress percentage** (0–100) rides alongside the stage. Engineers set both the current stage and the progress percentage when they log an update (§5.2). Progress is used across dashboards to summarise how far along active builds are.

---

## 5. The build: engineers, updates, photos, and time

Once an order is at quote, it enters the engineer **Available Jobs** pool. From there the build is driven entirely by engineers logging structured updates.

### 5.1 Claiming and collaborating

```mermaid
flowchart TD
    Pool["Available Jobs pool<br/>(status = quote, no engineer)"] --> Claim["Engineer claims a job"]
    Claim --> Primary["Claiming engineer becomes<br/>PRIMARY engineer"]
    Primary --> Inprog["Order moves to 'in_progress'"]
    Inprog --> Assign{"Need help?"}
    Assign -->|"primary or admin adds"| Collab["Collaborator engineer<br/>added to the job"]
    Assign -->|no| Solo["Primary works solo"]
```

- **Claiming.** An engineer claims an unclaimed job (one still at **quote** with no primary engineer). The claimer becomes the **primary engineer** and the order immediately moves to **in_progress**. A job can only be claimed once; a second engineer attempting to claim it is rejected.
- **Collaborators.** The **primary engineer or an admin** can add further engineers as **collaborators** on the job. Collaborators cannot be added to a completed or cancelled job. Each engineer (primary or collaborator) has their own independent work timer (§5.4).

The distinction between primary and collaborator, and exactly what each role may do, is covered in [Chapter 01 — Actors, Roles & Permissions](01-chapter-actors-roles-and-permissions.md).

### 5.2 Progress updates

An assigned engineer logs an **update** to record progress. Each update can carry:

| Update field | What it does |
|--------------|--------------|
| Stage | Moves the order to a chosen stage in the pipeline. |
| Progress (0–100) | Sets the overall completion percentage (values are clamped into 0–100). |
| Note | A short free-text note (trimmed to 500 characters). |
| Flagged | Marks the update — and the order — as needing attention. |
| Component statuses | Updates one or more parts to a new lifecycle status (§5.3). |

Every update is permanently logged as a timeline entry, including a **snapshot** of the full component list at that moment — so the history shows not just "progress 60%" but exactly which parts were installed when. Only an engineer **assigned to that job** may submit updates, and updates cannot be logged against a completed or cancelled order. Each update also syncs to the CRM as a timeline note.

### 5.3 The component lifecycle

As the build proceeds, each part moves through a small set of statuses. These are the line items the customer sees ticking off in the tracking view.

```mermaid
stateDiagram-v2
    [*] --> pending: seeded from configuration
    pending --> in_progress: engineer starts the part
    in_progress --> installed: part fitted & verified
    pending --> installed: fitted in one step
    in_progress --> issue: problem found
    pending --> issue: problem found
    issue --> in_progress: rework
    issue --> installed: resolved
    installed --> [*]
```

| Component status | Meaning |
|------------------|---------|
| **pending** | Not yet started. Every component is seeded in this state. |
| **in_progress** | The engineer is actively fitting this part. |
| **installed** | The part is fitted and verified — the "done" state for a line item. |
| **issue** | A problem was found (wrong part, damage, fitment problem). Signals attention is needed. |

> **Note:** Component statuses are set by engineers through updates and are independent of the overall order **status** and **progress**. A part marked `issue` does not by itself block the order; it is a signal for the workshop and shows up on dashboards as an attention item.

### 5.4 Time tracking

Each engineer tracks their own labour time per job using a simple start/stop timer that accumulates total seconds. There is no single job-level clock — time is recorded **per engineer per job**, so a job worked by three people accrues three independent timers.

| Rule | Behaviour |
|------|-----------|
| Who can time | Only an engineer **assigned to the job** (primary or collaborator). |
| Start | Begins a timing session. Starting a timer that is **already running** is rejected — no double-start. |
| Stop | Ends the session, adds the elapsed seconds to that engineer's running total, and clears the active session. Stopping a timer that **is not running** is rejected. |
| Total | The job stores each engineer's accumulated total; dashboards can show a **live** total that includes the currently-running session. |
| Reporting | Totals are reported in seconds and rounded hours (total ÷ 3600). |

> **Warning:** A timer left running keeps accruing time until it is explicitly stopped — there is no automatic stop at end of shift or on job completion. Operations should ensure engineers stop timers when they finish, or labour totals will overstate.

### 5.5 Photos

Engineers can attach **photos** to a job — typically tied to a specific update — to evidence the build (e.g. a fitted light bar). Each photo can carry a caption and a stage label. Only an engineer assigned to the job may upload, photos are stored in cloud storage, and when attached to an update they also sync to the CRM timeline. Photo storage mechanics are in [Chapter 14 — Integrations](14-chapter-integrations.md).

### 5.6 Estimated hours

An assigned engineer can record an **estimated hours to completion** for the job (a positive number). This is an expectation-setting figure surfaced on tracking and dashboards; it is independent of the actual time tracked in §5.4.

---

## 6. The order status model

Status is the single most important field on an order: it governs what every actor is allowed to do. There are five statuses.

| Status | Meaning | How it is reached |
|--------|---------|-------------------|
| **quote** | Agreed in principle, not committed. Customer can still edit config and cancel; no engineer owns it. | Set automatically on order creation. |
| **in_progress** | Committed and being built by an engineer. | Set automatically when an engineer **claims** the job. |
| **awaiting_parts** | Build paused pending parts (backorder). | Set **only** by an admin override. |
| **completed** | Build finished and delivered. | Set automatically on final-stage 100% completion, or by an admin override. |
| **cancelled** | Order voided. | Set by the **customer** (quote only) or by an admin override. |

### 6.1 Who can trigger each transition

```mermaid
stateDiagram-v2
    [*] --> quote: customer creates order
    quote --> in_progress: engineer claims job
    quote --> cancelled: customer cancels
    in_progress --> completed: auto (final stage @ 100%)
    quote --> in_progress: admin override
    quote --> awaiting_parts: admin override
    quote --> completed: admin override
    quote --> cancelled: admin override
    in_progress --> awaiting_parts: admin override
    in_progress --> cancelled: admin override
    in_progress --> completed: admin override
    awaiting_parts --> in_progress: admin override
    awaiting_parts --> completed: admin override
    awaiting_parts --> cancelled: admin override
    completed --> [*]
    cancelled --> [*]
```

| Transition | Trigger | Who | Conditions |
|------------|---------|-----|------------|
| (create) → **quote** | Order creation | Customer | Name, vehicle, upfit type supplied. |
| quote → **in_progress** | Claim job | Engineer | Job is at quote and has no primary engineer. |
| in_progress → **completed** | Auto-completion | Engineer (indirectly) | An update sets the **final** stage **and** progress = 100% (§6.2). |
| quote → **cancelled** | Cancel | Customer (own order) | Order is still at quote. |
| **any → any allowed status** | Manual override | Admin | Target must be one of the five statuses; admin only. |

> **Note:** The two ordinary, automatic transitions are *claim* (quote → in_progress) and *auto-completion* (→ completed). Everything else — pausing for parts, reopening, force-completing, or cancelling a committed build — is an **admin override** (§8). There is no built-in "engineer marks awaiting_parts" or "customer reopens" path; those go through an admin.

### 6.2 Auto-completion

The only automatic path to **completed** has three conditions, all of which must hold in a single engineer update:

1. The update names a **stage**, and
2. that stage is the **final** stage in the pipeline, and
3. the **progress** on that update is **100%**.

When all three are true, the order's status flips to **completed** as part of the same update. If progress is 100% but the stage is not the final one, the order does **not** complete — it simply records 100% on a non-final stage. This lets the workshop define exactly which milestone means "done."

---

## 7. Cancellation rules

Cancellation is deliberately restrictive to protect committed workshop work.

| Who | When they can cancel | Effect |
|-----|----------------------|--------|
| **Customer** | Only while the order is at **quote** | Status → cancelled. The customer cannot cancel once an engineer has claimed the job. |
| **Admin** | At any time, via status override | Status → cancelled (see §8). |

A customer attempting to cancel an order that has moved past quote is rejected and must contact an admin. Cancelling notifies the CRM of the status change. Cancelled jobs disappear from engineers' active workboards and cannot receive new updates, collaborators, or photos.

> **Warning:** "Customer can cancel" is strictly **quote-only**. The moment an engineer claims a job it is committed; from that point only an admin can cancel it. This is the business safeguard against a customer voiding a build that is already underway.

---

## 8. Admin overrides

Admins are the escape hatch for everything the ordinary flow does not cover. An admin can **manually set an order to any of the five statuses** — this is how the platform handles parts backorders (`awaiting_parts`), force-completing, reopening a job, or cancelling a committed build.

Override rules:

- The target must be a valid status (`quote`, `in_progress`, `awaiting_parts`, `completed`, `cancelled`); anything else is rejected.
- Only an **admin** may override status — engineers and customers cannot.
- Setting the status to its current value is a **no-op** (acknowledged but nothing changes, and no duplicate CRM sync fires).
- Every real change syncs the new status to the CRM.

Admins can also act on a customer's behalf — for example, updating the saved configuration of any order (subject to the same quote/in_progress rule from §3.2) and assigning collaborator engineers to any active job. The full admin capability set is in [Chapter 01 — Actors, Roles & Permissions](01-chapter-actors-roles-and-permissions.md).

---

## 9. The cost and money logic

The money model on the platform is intentionally simple at this stage:

- Each order carries a single **cost** figure — the quoted price — supplied at creation and defaulting to `0` if omitted.
- Cost is **not** automatically computed from the configuration or the parts list; it is a value set on the order (typically the quoted price agreed with the customer).
- Dashboards derive **revenue and spend** purely from this field: completed-order cost is summed into completed revenue / completed spend figures, and averages (e.g. average completed-order value) are taken across completed orders. See [Chapter 04 — Tracking, Engineer & Dashboards](04-chapter-tracking-engineer-and-dashboards.md).
- There is no invoicing, payment capture, tax, discount, or line-item pricing logic in the platform today.

> **Warning:** Because cost is a free-set field with no derivation from components, an order can legitimately sit at cost `0` (the default). Treat unpriced orders as "quote not yet costed" rather than "free." This and the absence of any payment/invoicing flow are catalogued in [Chapter 16 — Roadmap, Known Gaps & Glossary](16-chapter-roadmap-known-gaps-and-glossary.md).

---

## 10. Putting it together — a worked flow

A typical, uneventful order in business terms:

1. A fleet manager configures a Ford Explorer with a roof light bar (×1) and a console upfit, names the order, and submits it. → Order `ORD-0051` / `JOB-0051` created at **quote**, stage **Order Placed**, with two components seeded: "Light Bar" (light, qty 1, pending) and "Console" (upfit, qty 1, pending).
2. The job appears in the engineer pool. An engineer claims it → becomes **primary**, order moves to **in_progress**.
3. The engineer starts their timer, logs an update moving to the **In Progress** stage at 40%, marks the light bar **in_progress**, and uploads a photo.
4. The engineer finishes, logs a final update on the **Complete** stage at **100%** with both components **installed**, and stops the timer. → The order **auto-completes**.
5. The customer sees the completed build and photos in their tracking view; dashboards roll the order's cost into completed revenue.

---

## See also
**How this is built →** [Chapter 11 — Order & Job Lifecycle (Technical)](11-chapter-order-and-job-lifecycle-technical.md) — the classes, methods, and SQL that implement every flow in this chapter.

- [Chapter 12 — Data Model & Database](12-chapter-data-model-and-database.md) — the orders, components, engineers, updates, photos, and stages tables behind these workflows, and the status/component enums.
- [Chapter 09 — Backend Architecture & API Reference](09-chapter-backend-architecture-and-api-reference.md) — the order and job endpoints that drive each transition.
- [Chapter 01 — Actors, Roles & Permissions](01-chapter-actors-roles-and-permissions.md) — exactly which actor may trigger each action referenced here.
- [Chapter 04 — Tracking, Engineer & Dashboards](04-chapter-tracking-engineer-and-dashboards.md) — how progress, components, time, and cost surface to customers, engineers, and admins.
