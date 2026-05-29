# Chapter 04 — Tracking, Engineer Workboard & Dashboards

> This chapter covers the three operational surfaces where the upfitting work becomes visible
> and gets done: the customer-facing **Tracking** view, the **Engineer Workboard**, and the
> role-aware **Dashboards**. It explains what each surface shows, what every element means, and
> how each role uses them through a normal working day.

**Audience:** Owners, product, operations, support staff, and engineers (as users of the tool).
**Prerequisites:** [Chapter 01 — Actors, Roles & Permissions](01-chapter-actors-roles-and-permissions.md)
for who the three roles are, and [Chapter 02 — Business Logic & Workflow Flows](02-chapter-business-logic-and-workflow-flows.md)
for the order/job lifecycle these screens visualize.
**In this chapter:**
- The customer **Tracking** view — progress, stages, components, technician, photos, updates
- The **Engineer Workboard** — available jobs, my jobs, job detail, the progress update form
- The role-aware **Dashboard** — stat cards, activity feed, order snapshot, monthly chart
- Where each dashboard's numbers come from, by role
- How the three surfaces fit together day-to-day

---

## 1. The three surfaces at a glance

The platform presents the same underlying order/job data through three lenses, each tuned to a
different reader:

| Surface | Who uses it | Core question it answers |
|---------|-------------|--------------------------|
| **Tracking view** | The customer who placed the order | "Where is my build, who is working on it, and what has happened so far?" |
| **Engineer Workboard** | Engineers | "What can I claim, what am I already working on, and how do I log progress?" |
| **Dashboard** | Everyone (customer / engineer / admin) | "What is the state of my world right now, and what just changed?" |

The Tracking view is read-only for the customer. The Workboard is where engineers *do the
work* — claiming, timing, and recording. The Dashboard is the landing page that summarizes
whichever role is signed in and routes the user into the other two surfaces.

> **Note:** All three surfaces are role-aware. The same dashboard page renders different stat
> cards, a different activity feed, and a different "active orders" list depending on whether a
> customer, engineer, or admin is signed in. The system decides this from the signed-in user's
> role, not from any choice the user makes.

---

## 2. The customer Tracking view

The Tracking view is the customer's window into a single live build. It is opened from an order
(for example, from the order list or a dashboard order card), and always refers to **one
specific order**. If it is opened without an order reference, it shows a friendly prompt asking
the customer to open it from an order. If the order does not exist or does not belong to the
signed-in customer, it shows a "couldn't load" message with a retry option — customers can only
ever track their own orders.

### 2.1 Layout

The page is built around a central **stage tracker** across the top, then a two-column body:
the left column carries the build detail (vehicle, components, activity), and the right column
carries the at-a-glance status (progress, technician, photos, quick actions).

### 2.2 What each element conveys

| Element | What it shows | Why the customer cares |
|---------|---------------|------------------------|
| **Page header** | The order reference, plus a "Flagged for review" badge if the build has been flagged | Confirms which order they are viewing and warns if something needs attention |
| **Stage tracker** | The ordered pipeline of build stages, each marked done (green check), active (the wrench, "IN PROGRESS"), or upcoming (clock), with the date a stage was reached | A visual "you are here" of how far the build has progressed through the standard pipeline |
| **Vehicle hero card** | Vehicle name, unit/fleet identifier, VIN, upfit type, and shop location, over the configured vehicle image | Confirms exactly which vehicle is being built |
| **Stats row** (on the hero) | Progress %, estimated time remaining, total cost, and the count of installed components vs. total | The four headline numbers of the build in one glance |
| **Component status list** | Every component on the order with its status — Installed, In Progress, Issue, or Pending — and a per-component progress bar | The customer can see precisely which parts are done and which are outstanding |
| **Activity feed** | A reverse-chronological list of updates posted against the build, each with the author, their role (Manager, technician, or an automated "Auto" event), a timestamp, the note, and a thumbnail if a photo was attached | The running story of the build in the words of the people doing it |
| **Build progress card** | A large progress ring repeating the overall percentage and time-remaining label | A focal status indicator for quick reassurance |
| **Assigned technician card** | The technician's name, certification, a live "Working now / Offline" indicator, badge, time logged, rating and jobs-done, and Call / Email buttons | Puts a named, contactable person behind the build; the live indicator shows whether the timer is currently running |
| **Build photos gallery** | A grid of progress photos (up to six shown), opening a full-screen viewer with caption and date | Visual proof of work as it happens |
| **Quick actions** | Contact-technician and back-to-orders shortcuts | Fast next steps |

A few behaviors worth calling out:

- **The technician's "Working now" light is live.** It reflects whether that engineer's timer
  is currently running on this job. When it is, the customer effectively sees that someone is
  actively on their vehicle right now.
- **Time logged** is shown as hours and minutes of accumulated work, only when there is time to
  show.
- **Sections hide when empty.** If no components, photos, or updates exist yet, those cards are
  hidden or show a gentle placeholder (for example, "No updates yet — your technician will post
  progress here") rather than empty boxes. The technician card shows "Awaiting assignment"
  until an engineer is assigned.
- **Updates collapse.** Only the three most recent updates are shown by default, with a "Show
  more" control to expand the full history.

---

## 3. The Engineer Workboard

The Workboard is the engineer's home base. It has three zones: a strip of **my active jobs** at
the top, a **search box**, and a grid of **available jobs** waiting to be claimed.

### 3.1 Available jobs (the claim queue)

The available-jobs grid lists unclaimed jobs sitting in the queue. Each job card shows the
order/job reference, the vehicle, the unit and upfit type, a tier badge (Elite / Premium /
Basic), the part count, the date it was created, and the cost. Each card has two actions:

- **Claim** — the engineer takes ownership of the job. On a successful claim, a confirmation
  toast appears, both lists refresh, and the engineer is taken straight into that job's detail
  page to start work.
- **View (›)** — open the job detail without claiming, to inspect it first.

The search box filters the available list by vehicle, agency, job reference, or unit, so an
engineer can quickly find a specific job in a busy queue. When the queue is empty, the board
says "No jobs in the queue right now"; when a search matches nothing, it says "No jobs match
your search."

> **Note — claim ownership rules.** Claiming establishes the engineer as the job's owner.
> Additional engineers can participate as collaborators while one engineer is the **primary**.
> The business rules behind primary-vs-collaborator and what each may change are covered in
> [Chapter 01 — Actors, Roles & Permissions](01-chapter-actors-roles-and-permissions.md) and
> [Chapter 02 — Business Logic & Workflow Flows](02-chapter-business-logic-and-workflow-flows.md).

### 3.2 My active jobs

Above the queue, a horizontal strip shows the jobs this engineer currently owns or collaborates
on. Each card shows the vehicle, unit, current stage, a progress bar, a live timer badge when
the timer is running on that job, and a **★ Primary** or **Collaborator** label. Clicking a card
opens that job's detail page. The strip only appears when the engineer has active jobs.

### 3.3 The job detail page

Opening a job (from a claim, from the my-jobs strip, or via View) lands on the job detail page —
the engineer's full working view of one job. It is organized as a hero header plus a tabbed
body and a sidebar.

The **hero** repeats the vehicle, customer, unit, and upfit type, and carries the two
always-visible controls an engineer reaches for most:

- **The timer button** — start/pause the work clock for this job. The displayed total is the
  job's accumulated time; pressing it starts or stops a live session. This is the data that
  feeds "time logged" on the customer Tracking view and "hours logged" on dashboards.
- **The flag button** — mark the job as flagged for review (or clear it). Flagging is how an
  engineer escalates a problem so it shows up on the customer's and admin's screens.

The **stats row** summarizes progress %, installed-vs-total components, open issues, due date,
and elapsed-vs-estimated hours.

The **tabbed body** carries four tabs:

| Tab | Contents |
|-----|----------|
| **Parts** | Every component, grouped so any **Issue** components surface at the top under "Needs Attention," then all components. Each row expands to show status and any note. |
| **Stages** | The build's stage timeline with the active stage highlighted and per-stage notes. |
| **Photos** | The build's progress photos, plus an "Add Photo" tile that jumps to the update form. |
| **Activity** | The update history for this job. |

The **sidebar** carries job details (job ID, order, bay, due date, started, customer), any job
notes, a progress breakdown (installed / in progress / issues), and a prominent **Log Update &
Photos** call to action.

> **Warning — read-only status chips on the detail page.** On the job *detail* page, the
> per-component status buttons are presently inert (selecting an alternate status does not
> persist) — changing component status is done through the **update form** (§3.4), which is the
> single place that writes progress back. This is noted in
> [Chapter 16](16-chapter-roadmap-known-gaps-and-glossary.md).

### 3.4 The progress update form

The update form is where an engineer records what happened. It is the one screen that writes the
build forward, and the customer Tracking view and dashboards reflect whatever is submitted here.
The form has four inputs plus a live summary:

| Input | Purpose |
|-------|---------|
| **Current stage** | Select which stage the build is now in; pre-filled to the job's current stage. |
| **Overall progress** | A 0–100% slider (with 0/25/50/75/100 quick stops) setting the headline progress. |
| **Update note** *(required)* | A free-text note (up to 500 characters) describing what was done, issues, and next steps. Can also flag the job for review. |
| **Photos** *(required)* | Drag-and-drop or browse to attach one or more progress photos, each with an optional caption. |
| **Quick status** | A tap-to-cycle control in the sidebar that advances each component through Pending → In Progress → Installed → Issue. |

Both a note **and** at least one photo are required before the update can be submitted — the
Submit button stays disabled and inline hints explain what is missing. On submit, the update is
saved first; then any photos are uploaded and attached to that update. A success screen confirms
how many photos were uploaded and the progress level set, and offers to return to the job or log
another update.

> **Note — why photos are mandatory.** Requiring a photo on every update is a deliberate quality
> and accountability measure: it gives the customer visual proof of progress and gives admins an
> auditable trail of the physical build. The business rationale and the server-side handling
> (including auto-completion when progress reaches 100%) are detailed in
> [Chapter 02](02-chapter-business-logic-and-workflow-flows.md) and
> [Chapter 11 — Order & Job Lifecycle (Technical)](11-chapter-order-and-job-lifecycle-technical.md).

```mermaid
flowchart LR
    Q["Available jobs<br/>(claim queue)"] -->|Claim| D["Job detail page"]
    Q -->|View| D
    M["My active jobs strip"] --> D
    D -->|Log Update & Photos| F["Progress update form"]
    F -->|note + photo + progress| S["Update saved,<br/>photos uploaded"]
    S --> D
    D -->|timer start/stop| T["Time logged"]
    D -->|flag| FL["Flagged for review"]
```

---

## 4. The role-aware Dashboard

The Dashboard is the landing page after sign-in. It greets the user by name and time of day,
shows their role, and lays out four stat cards, an active-orders snapshot, a six-month activity
chart, and an activity feed. Every part of it changes shape by role. A refresh control re-pulls
all data, and for engineers with a running timer, a **live timer badge** ticks in the header.

### 4.1 Stat cards by role

The four headline stat cards are the clearest expression of the role differences:

| Role | Card 1 | Card 2 | Card 3 | Card 4 |
|------|--------|--------|--------|--------|
| **Customer** | Total Orders (+ cancelled count) | Active Now (+ avg progress) | Completed (all time) | Total Spend (+ amount paid) |
| **Engineer** | Active Jobs (+ awaiting parts) | Done This Month (+ all-time) | Hours Logged (+ updates this month) | Board Queue (unclaimed jobs) |
| **Admin** | Total Orders (+ pending quote) | In Progress (+ flagged) | Revenue / Month (+ total) | Engineers active/total (+ customers) |

### 4.2 Widgets by role

Beyond the stat cards, the rest of the dashboard adapts as follows:

| Widget | Customer | Engineer | Admin |
|--------|----------|----------|-------|
| **Welcome line** | Count of active orders | Count of active jobs + live timer badge if a timer is running | Count of active orders |
| **Active snapshot** ("Your Upfits" / "My Active Jobs" / "Active Orders") | Their active orders; each card links to the Tracking view and names the assigned engineer | Their in-progress jobs; each card links to the job detail, shows a **live ticking timer** when running, plus installed/total components and issue counts | All open orders (flagged surfaced first); each card shows customer and engineer assignment |
| **Activity feed** | Updates on their own orders | Their own updates + new unclaimed jobs (last 3 days) + flagged alerts on their jobs | All updates platform-wide, with flagged items marked, plus customer/agency context |
| **Six-month chart** | Their orders placed vs. completed | Their jobs placed vs. completed | Platform-wide placed vs. completed |
| **Status breakdown** | Mix of their active orders by status | Mix of their active jobs by status | Mix of open orders by status |

The active-order cards are clever about routing: for an engineer they link into the job detail
page (to keep working), while for a customer or admin they link into the read-only Tracking view.

> **Note — the live timer.** On an engineer's snapshot card and in the header badge, the timer
> is not a static number. It adds the elapsed seconds of the current session to the stored total
> and ticks every second, so the engineer (and, on the Tracking view, the customer) sees real
> elapsed time while work is underway.

### 4.3 The admin leaderboard

The backend also exposes an **engineer leaderboard** for admins — a ranked view of engineer
performance (jobs assigned, completed, active, flagged, hours logged, updates, and photos),
sorted by completed jobs. It is intended to give owners and operations a fair, data-driven view
of throughput and workload across the team.

> **Warning — leaderboard not yet surfaced.** The leaderboard data is produced by the backend
> and is admin-only, but the current dashboard does **not** yet render it as a widget. It is
> available to build on but is not visible to admins today. Logged for
> [Chapter 16](16-chapter-roadmap-known-gaps-and-glossary.md).

### 4.4 Where the numbers come from, by role

Each dashboard widget is assembled from a small set of role-specific data sources. The diagram
below shows which sources feed which role's dashboard. (These are functional groupings, not
endpoints — the technical detail lives in [Chapter 09](09-chapter-backend-architecture-and-api-reference.md).)

```mermaid
flowchart TB
    subgraph Sources["Underlying data"]
        Orders["Orders<br/>(status, progress, cost, stage)"]
        Assign["Engineer assignments<br/>(primary/collaborator, timers)"]
        Updates["Progress updates & photos"]
        Stages["Stage pipeline"]
        Users["Users<br/>(engineers, customers)"]
    end

    subgraph Cust["Customer dashboard"]
        CS["Own orders summary"]
        CA["Own-order activity"]
        CC["Own orders chart"]
    end
    subgraph Eng["Engineer dashboard"]
        ES["Claimed-job summary + live timer"]
        EA["Own updates + new jobs + flags"]
        EC["Own jobs chart"]
    end
    subgraph Adm["Admin dashboard"]
        AS["Platform-wide summary + revenue"]
        AA["All activity"]
        AC["Platform chart"]
        AL["Engineer leaderboard"]
    end

    Orders --> CS & ES & AS & CC & EC & AC
    Stages --> CS & ES & AS
    Updates --> CA & EA & AA
    Assign --> ES & AS & AL
    Users --> AS & AL

    %% engineer-specific extra source: unclaimed jobs come from Orders too
    Orders --> EA
```

The same four data services (a role-aware **summary**, an **activity feed**, an **orders
snapshot**, and **chart data**) back every role's dashboard; each branches internally on the
signed-in role to return the right slice. The admin-only **leaderboard** is a fifth service. The
customer Tracking view and the Workboard draw from the same orders, assignments, updates, and
stages, just shaped for a single order or for an engineer's queue.

---

## 5. How the surfaces work together day-to-day

A typical day threads all three surfaces:

1. **An order arrives.** A customer's submitted order becomes an unclaimed job and shows up in
   the engineer **Workboard** queue and in the admin **Dashboard** activity feed.
2. **An engineer claims it.** From the Workboard, the engineer claims the job, lands on the job
   detail page, and starts the **timer**.
3. **Work is logged.** As components go in, the engineer submits **updates** with notes and
   photos from the update form, moving the stage and progress forward — flagging anything that
   needs review.
4. **The customer watches live.** Each update appears on the customer **Tracking** view — the
   stage tracker advances, the component list fills in, photos arrive, and the technician's
   "Working now" light reflects the live timer.
5. **Everyone sees the rollup.** The role-aware **Dashboards** summarize all of this: the
   customer sees their spend and active builds, the engineer sees hours logged and queue depth,
   and the admin sees revenue, flagged items, and engineer activity across the platform.

This is the operational heartbeat of the platform: the Workboard is where work is recorded, the
Tracking view is where it is witnessed, and the Dashboards are where it is summarized.

---

## See also
**How this is built →** [Chapter 09 — Backend Architecture & API Reference](09-chapter-backend-architecture-and-api-reference.md) — the role-aware summary, activity, snapshot, chart, and leaderboard services that feed these screens.
**How this is built →** [Chapter 11 — Order & Job Lifecycle (Technical)](11-chapter-order-and-job-lifecycle-technical.md) — claim/assign, progress updates, timer math, photo upload, and auto-completion behind the Workboard.

- [Chapter 01 — Actors, Roles & Permissions](01-chapter-actors-roles-and-permissions.md) — the customer/engineer/admin roles these surfaces are tailored to.
- [Chapter 02 — Business Logic & Workflow Flows](02-chapter-business-logic-and-workflow-flows.md) — the order/job lifecycle, status transitions, and time-tracking rules these screens visualize.
- [Chapter 03 — The Configurator Experience](03-chapter-the-configurator-experience.md) — where the orders these surfaces track are first created.
- [Chapter 16 — Roadmap, Known Gaps & Glossary](16-chapter-roadmap-known-gaps-and-glossary.md) — the unsurfaced leaderboard and the inert detail-page status chips noted here.
