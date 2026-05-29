# Chapter 01 — Actors, Roles & Permissions

> This chapter defines the three people who use NextGen Upfitters — the **customer**, the
> **engineer**, and the **admin** — and states, in plain business terms, exactly what each one
> can and cannot do across the platform. It is the authority on ownership, claim/assignment,
> and override rules that the rest of Part A relies on.

**Audience:** Owners, product, and operations staff who need to reason about who is allowed to
do what — for support, policy, training, and oversight.
**Prerequisites:** [Chapter 00 — Executive Overview](00-chapter-executive-overview.md) for the
end-to-end story; no technical background required.
**In this chapter:**
- The three actors and how a person becomes each one
- The single most important rule: ownership
- A full actor × capability matrix
- Access rules per workflow (orders and jobs)
- The primary engineer vs. collaborator distinction
- What each actor explicitly *cannot* do, and why

---

## 1. The three actors

Everyone who signs in is exactly one of three roles. A person's role is fixed on their account
and determines which parts of the platform they can reach and what actions are available to
them.

| Actor | Who they are | What they primarily do |
|-------|--------------|------------------------|
| **Customer** | Agencies and fleet managers who buy upfits (the role is named "user" internally). | Configure vehicles in the 3D builder, place orders, track builds, and view their own order history. |
| **Engineer** | Installation staff in the shop who perform the physical upfit work. | Pick up unclaimed jobs, log progress, upload photos, track their working time, and set time estimates. |
| **Admin** | Operations managers and platform owners who supervise the whole business. | See all orders and jobs, override order status, assign engineers, and view performance analytics. |

> **Note:** New self-service sign-ups always become **customers** by default. Engineer and
> admin accounts are elevated deliberately by the business — there is no public path to become
> one. The procedure for promoting an account is documented in the technical companion,
> [Chapter 13 — Authentication & Authorization](13-chapter-authentication-and-authorization.md).

Roles are *additive in seniority but not strictly nested.* An admin can see and override almost
everything, but the day-to-day "hands-on-the-tools" job actions (claim, timer, photos) are the
engineer's world; an admin participates in them only where the rules explicitly allow.

---

## 2. The ownership rule (the rule everything else hangs off)

The most important access rule on the platform is simple:

> **A customer can only ever see and act on their own orders.** There is no way for one
> customer to view, configure, cancel, or otherwise touch another customer's order.

This single rule shapes the entire customer experience. When a customer lists their orders,
they see only theirs. When they open an order's detail, the system confirms the order belongs
to them before showing it — a request for someone else's order is answered as "not found,"
never as "forbidden," so the existence of other customers' orders is never revealed.

Engineers and admins are exempt from the ownership rule for **viewing** — they can open any
order or job because their work requires it — but they remain bound by the action-specific
rules in §4 (an engineer still cannot, for example, edit a job they are not assigned to).

---

## 3. Actor × capability matrix

The table below is the master summary. Each row is a capability; each cell states whether the
actor can perform it. Conditional permissions are marked and explained in the footnotes.

| Capability | Customer | Engineer | Admin |
|------------|:--------:|:--------:|:-----:|
| Configure a vehicle in the 3D builder | Yes | Yes | Yes |
| Create / place an order | Yes | Yes | Yes |
| View **own** orders | Yes | Yes | Yes |
| View **any** order / job | No | Yes | Yes |
| Edit an order's 3D configuration | Own order, limited stage ¹ | No | Any order ² |
| Cancel an order | Own order, quote stage only ³ | No | Via override ⁴ |
| See the list of unclaimed jobs | No | Yes | Yes |
| Claim an unclaimed job (become primary) | No | Yes | Yes |
| Assign a collaborator to a job | No | Primary only ⁵ | Yes |
| Log a progress update / set progress % | No | Assigned only ⁶ | Assigned only ⁶ |
| Upload job photos | No | Assigned only ⁶ | Assigned only ⁶ |
| Start / stop the work timer | No | Assigned only ⁶ | Assigned only ⁶ |
| Set estimated hours for a job | No | Assigned only ⁶ | Assigned only ⁶ |
| Override an order's status to any value | No | No | Yes |
| View platform-wide data (all orders, all jobs) | No | Jobs only | Yes |
| View the engineer performance leaderboard | No | No | Yes |

**Footnotes**

1. **Customer config edits** are allowed only while the order is at an early stage — the
   **quote** stage, or once it is **in progress**. Once a build has moved past those, the
   customer can no longer change the configuration. See §4.1.
2. **Admin config edits** can be made on any order regardless of owner; the admin acts on the
   customer's behalf rather than being subject to the ownership check.
3. **Customer cancellation** is permitted **only while the order is still a quote** — i.e.
   before any engineer has claimed it. After that point the customer cannot cancel; only an
   admin can change the status. See §4.1.
4. **Admins do not "cancel"** through the customer path — they reach the same outcome through
   the status-override capability, which can set an order to *cancelled* (or any other valid
   status) at any time. See §4.3.
5. **Collaborator assignment** is restricted to the job's **primary engineer** or an **admin**.
   A collaborator engineer cannot pull in further engineers. See §5.
6. **"Assigned only"** means the actor must already be on the job's engineer roster (as primary
   or collaborator). Logging updates, uploading photos, running the timer, and setting estimated
   hours all require active assignment. An admin who is not assigned to a job does not get these
   hands-on actions through their admin role alone — they would assign themselves first. See §5.

---

## 4. Access rules per workflow

This section breaks the matrix down by workflow so operations staff can answer "who can do X to
an order/job?" directly. The *sequence* of these actions — the full order-to-delivery flow —
is the subject of [Chapter 02](02-chapter-business-logic-and-workflow-flows.md); here we cover
only **who is permitted**.

### 4.1 The order (the customer's view of the work)

| Action on an order | Who may do it | Conditions |
|--------------------|---------------|------------|
| **Create** | Any signed-in user | Must supply a vehicle, an order name, and an upfit type. A new order starts life at the **quote** stage. |
| **View own** | The customer who owns it | Always. |
| **View any** | Engineer, Admin | No ownership restriction — needed to do and supervise the work. |
| **Edit configuration** | Owning customer; Admin (any order) | Only while the order is at **quote** or **in progress**. Editing re-syncs the build's component list to match the new design. |
| **Cancel** | Owning customer | Only while the order is still a **quote** (un-claimed). |
| **Change status freely** | Admin only | Any time, to any valid status — see §4.3. |

> **Warning:** The "cancel" action and the "override to cancelled" action are *different
> doors to a similar outcome.* A customer's cancel is a narrow right that closes the moment an
> engineer claims the job. An admin's override is unconstrained. Support staff should route a
> post-quote cancellation request to an admin, not tell the customer to "just cancel it" — the
> customer no longer can.

### 4.2 The job (the engineer's view of the same work)

Every order is also a **job** once it reaches the shop floor. Engineers act on jobs.

| Action on a job | Who may do it | Conditions |
|-----------------|---------------|------------|
| **See unclaimed jobs** | Engineer, Admin | The list shows only jobs still at **quote** with no primary engineer yet. |
| **Claim** | Engineer, Admin | Only an *unclaimed, quote-stage* job. Claiming makes the claimer the **primary engineer** and moves the order to **in progress**. |
| **Assign a collaborator** | Primary engineer, Admin | The job must not be completed or cancelled. |
| **Log a progress update** | Any assigned engineer | The job must not be completed or cancelled. Includes setting a progress percentage and flagging issues. |
| **Upload photos** | Any assigned engineer | The actor must be on the job's engineer roster. |
| **Start / stop work timer** | Any assigned engineer | Each engineer has their own timer; time accumulates per person. |
| **Set estimated hours** | Any assigned engineer | The actor must be on the job's roster. |

> **Note:** A job can only be claimed once. Once it has a primary engineer it disappears from
> the "available jobs" list, so two engineers cannot accidentally claim the same work.

### 4.3 Admin overrides and oversight

Admins sit above the order/job split and have two powers no one else has:

| Capability | What it means in practice |
|------------|---------------------------|
| **Status override** | An admin can set any order to any valid status — *quote, in progress, awaiting parts, completed,* or *cancelled* — regardless of where it currently sits or who owns it. This is the escape hatch for exceptions (a stuck build, a refund, a manual completion). |
| **Assign engineers** | An admin can add a collaborator to any active job without being its primary engineer. |
| **See everything** | Admins view all orders and jobs and a platform-wide dashboard — totals, revenue, and an **engineer performance leaderboard** that no other role can see. |

The set of statuses an admin may apply is fixed: *quote, in progress, awaiting parts,
completed,* and *cancelled*. Anything outside that list is rejected. Setting a status to the
value it already holds is treated as a harmless no-op.

---

## 5. Primary engineer vs. collaborator

A job can have **one primary engineer** and **any number of collaborators**. The distinction
matters because the two are not equal in authority.

| Aspect | Primary engineer | Collaborator |
|--------|------------------|--------------|
| How they join the job | By **claiming** an unclaimed job — the act of claiming makes them primary and starts the build. | By being **assigned** to the job by the primary engineer or an admin. |
| How many per job | Exactly one. | Any number. |
| Can assign other engineers? | Yes. | No. |
| Can log updates, photos, timer, estimates? | Yes. | Yes — collaborators are full working members of the job. |
| Appears as the job's lead | Yes — the primary is the engineer shown against the order. | No — listed among the team. |

In short: **claiming establishes leadership; assignment adds hands.** The primary engineer is
accountable for the job and is the only engineer who can grow the team; collaborators do the
work alongside them but cannot reshape the roster. Both record their own time independently, so
the business can see how many hours each engineer personally put into a build.

```mermaid
flowchart LR
    A["Unclaimed job<br/>(quote, no engineer)"] -->|engineer claims| B["Primary engineer set<br/>order → in progress"]
    B -->|primary or admin assigns| C["Collaborator added"]
    B --> D["Logs updates, photos,<br/>timer, estimates"]
    C --> D
```

> **Warning:** Being an admin is **not** the same as being assigned. An admin can *view* any
> job and can *assign* engineers, but the hands-on actions (updates, photos, timer, estimates)
> require the actor to be on the job's roster. An admin who wants to log work would assign
> themselves to the job first.

---

## 6. What each actor explicitly cannot do

Stating the boundaries plainly avoids support confusion:

- **A customer cannot:** see or touch another customer's order; edit a configuration after the
  build has progressed beyond the early stages; cancel an order once it has been claimed;
  perform any engineer or admin action (claim jobs, log work, override status).
- **An engineer cannot:** override an order to an arbitrary status (only admins can); cancel an
  order through the customer path; assign collaborators unless they are the job's primary
  engineer; log work, upload photos, run a timer, or set estimates on a job they are **not**
  assigned to; see the admin performance leaderboard.
- **An admin cannot:** be surprised by ownership limits (they bypass them for viewing and
  acting on orders), but they still gain hands-on job actions only by being on the job's roster.

> **Note on layered enforcement.** These rules are enforced where the work is actually
> recorded, so they hold no matter how a request arrives. Separately, the customer-facing
> application also *hides* areas a role should not use (for example, steering unauthenticated
> visitors to sign in and keeping non-engineers away from the engineer workboard). That
> front-of-house gating is a convenience and a courtesy; the authoritative enforcement is
> described in [Chapter 13](13-chapter-authentication-and-authorization.md).

---

## See also
**How this is built →** [Chapter 13 — Authentication & Authorization](13-chapter-authentication-and-authorization.md) — how roles are issued, how tokens carry them, and where each permission check lives in code.

- [Chapter 00 — Executive Overview](00-chapter-executive-overview.md) — the platform and the end-to-end story these actors move through.
- [Chapter 02 — Business Logic & Workflow Flows](02-chapter-business-logic-and-workflow-flows.md) — the *sequence* of the actions gated here: order creation, the stage pipeline, status transitions, and time tracking.
- [Chapter 04 — Tracking, Engineer & Dashboards](04-chapter-tracking-engineer-and-dashboards.md) — the role-aware screens (customer tracking, engineer workboard, admin leaderboard) that surface these capabilities.
