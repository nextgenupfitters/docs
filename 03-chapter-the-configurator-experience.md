# Chapter 03 — The Configurator Experience

> This chapter describes the 3D vehicle configurator entirely from the user's seat: how a person picks a vehicle, paints it, sets the scene, mounts emergency lights and equipment, previews flash patterns with siren audio, and saves the result as an order. It also covers the two ways a build *starts* — the landing-page Start Wizard and the on-demand RFP (Request for Proposal) document flow.

**Audience:** Owners, product, operations, and support staff who need to understand and explain what the builder does — no engineering background required.
**Prerequisites:** [Chapter 00 — Executive Overview](00-chapter-executive-overview.md) for the end-to-end story; [Chapter 02 — Business Logic & Workflow Flows](02-chapter-business-logic-and-workflow-flows.md) for how a saved configuration becomes a tracked order.
**In this chapter:**
- The Start Wizard on the landing page (vehicle → year → build → tier → launch)
- The optional RFP generation flow (prompt → generating → PDF preview)
- The configurator screen layout: top bar, floating overlay, right sidebar
- Configuring a build: vehicle, color, scene, time of day, lights, upfits, presets
- Previewing flash patterns with audio and mute; opening doors and the trunk
- Saving, autosaving, loading, and exporting a screenshot
- A full runbook for configuring and saving an order

---

## 1. Where the journey begins

There are two entry points into a configuration, and they feed the same 3D builder:

1. **The Start Wizard** — a guided, five-step modal that appears on the public landing page. It captures the high-level intent (which vehicle, which mission profile, which equipment tier) and then launches the builder pre-loaded with those choices.
2. **A direct link to the builder** — for example, opening a saved order from the Orders list, or a teammate sharing a builder link. The builder reads the link and restores or pre-loads the matching configuration.

Both paths end in the same place: the full 3D configurator, where everything can be refined further.

> **Note:** The landing page also offers a "Skip to Dashboard" shortcut, so returning users who do not want the guided wizard can go straight to their workspace.

---

## 2. The Start Wizard (landing page)

The Start Wizard is a persistent modal that opens over the marketing landing page. It walks the user through five steps, shown as progress dots across the top. The user can move **Next** and **Back**; the first step has no Back, and selections are required before **Next** unlocks.

### 2.1 Step flow

```mermaid
flowchart TB
    Start(["Landing page loads"]) --> Vehicle["Step 1 — Vehicle<br/>pick a base vehicle"]
    Vehicle -->|Next| Year["Step 2 — Year<br/>pick a model year"]
    Year -->|Next| Build["Step 3 — Build Type<br/>mission profile (Patrol / Admin / Undercover)"]
    Build -->|Next| Tier["Step 4 — Specification<br/>component tier (light zones + upfits)"]
    Tier -->|Review| Confirm["Step 5 — Launch<br/>summary + sign-in / continue"]
    Confirm -->|Continue as user| Builder(["3D Builder opens, pre-loaded"])
    Confirm -->|Generate RFP| RFP["RFP sub-flow (Section 3)"]
    Confirm -->|Sign in needed| Login["Sign in, then launch"]
    Login --> Builder
    Vehicle -.Skip to Dashboard.-> Dash(["Dashboard"])
```

### 2.2 What each step asks for

| Step | What the user does | Notes |
|------|--------------------|-------|
| 1. Vehicle | Selects a base vehicle from a thumbnail grid (e.g. Ford Explorer, Dodge Charger, plus utility trucks). | The list is loaded from the catalog; while loading, a "Loading vehicles…" spinner shows. |
| 2. Year | Picks a model year from a row of buttons (2026 down to 2021). | The year is captured for the order summary and the RFP prompt; it does not change the 3D model. |
| 3. Build Type | Chooses a mission profile — Patrol, Admin, Undercover, etc. Each card shows a short description. | Build types are read from the shared build-template catalog. |
| 4. Specification | Chooses a component **tier** within the build. Each tier line shows how many light zones and upfits it includes. | Higher tiers add more lights and equipment. |
| 5. Launch | Reviews a summary (Vehicle / Year / Build / Tier) and either continues into the builder or signs in first. | If signed in, an identity card and a "Continue as {name}" button appear. If not, an email/password sign-in form appears inline. |

### 2.3 What "Launch" does

When the user continues from Step 5, the wizard builds a link to the builder carrying the chosen **vehicle**, **build**, and **tier**, and opens the configurator. The builder reads those values and automatically:

- selects the chosen vehicle and loads its 3D model;
- clears any existing equipment, then installs every light and upfit defined by the selected build tier.

The result is that the user lands in a fully pre-configured 3D scene matching their wizard choices, ready to refine.

> **Note:** Model **year** is recorded for the summary and the RFP document, but the 3D model shown is the vehicle's standard model regardless of the year chosen. Flag for operations: year is a labeling field, not a separate 3D asset.

---

## 3. The RFP generation flow

From the wizard's final step, a signed-in user can choose **Generate RFP** instead of opening the builder. This produces a procurement-style Request for Proposal document built around their configuration. It is a self-contained, three-screen sub-flow.

```mermaid
flowchart LR
    Confirm["Launch step<br/>(signed in)"] -->|Generate RFP| Prompt["Screen 1 — Prompt<br/>config summary + editable AI prompt"]
    Prompt -->|Generate RFP Document| Generating["Screen 2 — Generating<br/>20-step progress animation"]
    Generating -->|all steps complete| Preview["Screen 3 — Preview<br/>embedded PDF + actions"]
    Preview -->|Download| PDF(["PDF saved to device"])
    Preview -.Start over.-> Confirm
```

- **Screen 1 — Prompt.** Shows a 2×2 summary of the configuration (vehicle, year, build, tier with zone/upfit counts) and a large, **editable** prompt that has been pre-filled to describe the procurement request — scope of work, technical requirements, compliance standards, evaluation criteria, timeline, warranty, and pricing. The user can tweak the wording before generating.
- **Screen 2 — Generating.** A multi-step progress animation walks through ~20 named stages (e.g. "Company Intelligence Analysis", "Compliance & Legal Alignment", "Export & Formatting"), each with a short caption, a progress bar, and per-step status icons. It runs for roughly three-quarters of a minute, then auto-advances.
- **Screen 3 — Preview.** Displays the finished document in an embedded PDF viewer with a summary footer. **Download** saves the PDF to the user's device. **Share** and **Publish** are present but show a "Coming soon" tooltip.

> **Warning:** The RFP flow is a demonstration experience. The generation steps are a timed visual sequence rather than live document assembly, and the previewed/downloaded file is a fixed sample PDF — it does not yet vary by the user's actual selections. Share and Publish are not yet functional. See [Chapter 16](16-chapter-roadmap-known-gaps-and-glossary.md).

---

## 4. The configurator screen at a glance

Once the builder opens, the screen is organized into three control areas around a central 3D canvas.

```mermaid
flowchart TB
    subgraph Screen["Builder screen"]
        Top["Top bar (full width)<br/>logo · Save · Load · Screenshot · Reset View · Info"]
        Canvas["3D canvas (center)<br/>rotate / pan / zoom the vehicle"]
        Overlay["Floating overlay (bottom-left)<br/>Vehicle · Color · Time · Scene · Doors · Trunk"]
        BuildSel["Build selector (top-right)<br/>apply a build template + tier"]
        Side["Right sidebar (collapsible)<br/>Lights tab · Upfits tab"]
    end
    Top --- Canvas
    Overlay --- Canvas
    BuildSel --- Canvas
    Side --- Canvas
```

- **Top bar** — global actions for the whole configuration (save, load, screenshot, reset the camera, and a help dialog).
- **3D canvas** — the live model. The user rotates with left-click drag, pans with right-click drag, and zooms with the scroll wheel (these mappings are listed in the Info dialog).
- **Floating overlay (bottom-left)** — quick scene controls that change the vehicle and its environment.
- **Build selector (top-right)** — applies a complete equipment package (build + tier) in one click.
- **Right sidebar** — the **Lights** and **Upfits** tabs, where individual equipment is added or removed. It can be collapsed (a pill on its left edge) and, on mobile, opens from a floating "Configure" button.

### 4.1 Controls reference

| Control | Where it lives | What it does |
|---------|----------------|--------------|
| Logo + vehicle name | Top bar, left | Shows the product name, the current vehicle, and (once saved) the order name as a small chip. |
| **Save** | Top bar, right | First save opens a dialog to name the build; later saves silently overwrite. Shows a Saving / Saved / Save failed indicator. |
| **Load** | Top bar, right | Opens a list of saved orders to restore one into the builder. |
| **Screenshot** | Top bar, right | Downloads a PNG image of the current view. |
| **Reset View** | Top bar, right | Returns the camera to its default framing. |
| **Info** | Top bar, far right | Opens a dialog listing the rotate/pan/zoom controls and a feature summary. |
| Autosave indicator | Top bar (appears near Save) | Shows save status; once an order is being tracked, the build autosaves periodically. |
| **Vehicle** | Overlay (bottom-left) | Opens a popover to switch the base vehicle. |
| **Color** | Overlay | Opens a body-color popover: five quick swatches plus a custom hex/color picker with **Apply**. |
| **Time** | Overlay | Switches time of day (e.g. morning / noon / night); shows a loading overlay while the environment lighting changes. |
| **Scene** | Overlay | Switches the background environment (e.g. main road, side street, field). |
| **Doors** | Overlay | Toggles the vehicle doors open/closed (animated). |
| **Trunk** | Overlay | Toggles the trunk/rear open/closed (animated). |
| Build selector | Top-right panel | Pick a build, pick a tier, then **Apply Build** to install the whole package at once. |
| Lights tab | Right sidebar | Add/remove lights by zone; install recommended defaults; clear all; pick and preview a flash pattern. |
| Upfits tab | Right sidebar | Add/remove interior and exterior equipment (upfits). |
| Sidebar collapse pill | Sidebar left edge (desktop) | Collapses or expands the right sidebar. |
| Simulate / Stop | Lights tab footer | Starts/stops the flash-pattern animation on installed lights. |
| Mute / Unmute | Lights tab footer | Toggles the siren audio that plays alongside the pattern. |

---

## 5. Configuring a build

### 5.1 Vehicle, color, scene, and time of day

The bottom-left overlay handles the "stage" the vehicle sits on:

- **Vehicle** — switching the vehicle loads a new 3D model and resets its mount points.
- **Color** — five preset swatches (white, black, red, gray, blue) apply instantly; the custom picker lets the user dial in any hex value and press **Apply**. Body color affects only the painted bodywork — glass, chrome, tires, and trim are left alone.
- **Time of Day** — changes the environment lighting and sky; a branded "Loading Environment" overlay with a progress bar appears while the new lighting loads.
- **Scene** — swaps the background environment behind the vehicle (road, street, field), again with the loading overlay.

### 5.2 Doors and trunk

The **Doors** and **Trunk** buttons play the vehicle's open/close animations. Opening them is useful for placing and viewing **interior** equipment — some interior light mounts are designed to be seen with the doors open.

### 5.3 Installing lights

The **Lights** tab in the right sidebar lists every available light **zone** (grille, visor, roof, pillar, interior, and so on), grouped by category. For each zone the user can:

- **Tap a zone** to install or remove a light there. Installed zones turn green with a check; available zones show a plus.
- **Install Defaults** — installs the recommended set of zones in one click (zones marked "Recommended").
- **Clear All** — removes every installed light.

A progress bar and an "X / Y installed" badge show how complete the build is. The tab offers both a **list** view (with thumbnails and names) and a compact **icon grid** view.

### 5.4 Installing upfits

The **Upfits** tab works the same way for non-lighting equipment — consoles, partitions, push bumpers, and other accessories — adding and removing them on their own mount points.

### 5.5 Applying a build template (presets)

The top-right **Build selector** is the fastest way to a complete configuration. The user picks a build (e.g. Patrol), then a tier, then presses **Apply Build**. This clears any current lights and upfits and installs the entire package defined by that tier. After applying, the panel shows an "Applied: …" confirmation.

> **Note:** The Build selector is the working preset mechanism in the live builder. There is also a separate `PresetSelector` component that presents "Quick Start Presets"; its underlying apply action is not yet wired to install lights, so use the Build selector for reliable results. See [Chapter 16](16-chapter-roadmap-known-gaps-and-glossary.md).

---

## 6. Previewing flash patterns (with audio)

At the bottom of the **Lights** tab is the simulation footer:

- **Pattern picker** — a dropdown of emergency flash patterns: **Code 3 (Response)**, **Pursuit**, **Cruise**, and **Scene**. Each shows a short description.
- **Simulate / Stop** — starts or stops the pattern animation across all installed lights. While running, the status line reads "Flashing: {pattern}" with a pulsing indicator.
- **Mute / Unmute** — toggles the siren audio that plays in time with the pattern. Changing the pattern while simulating swaps both the visual animation and the matching sound.

> **Note:** Audio plays only while a pattern is actively simulating. Mute affects the sound only — the lights keep flashing. The deeper mechanics of zones, colors, and timing are covered in [Chapter 07 — Light System & Flash Patterns](07-chapter-light-system-and-flash-patterns.md).

---

## 7. Saving, autosaving, and loading

### 7.1 First save vs. resave

- The **first** time a user saves a build in a session, a **Save Configuration** dialog asks for a name (e.g. "Riverside PD — Unit 04") and creates a new order.
- After that, the build is associated with an order for the session, and pressing **Save** silently overwrites it. A small status indicator flashes **Saving… → Saved** (or **Save failed**).

### 7.2 Autosave

Once a build is tied to an order, the builder autosaves the current configuration on a short recurring interval, so unsaved work is unlikely to be lost mid-session.

> **Warning:** The current order association is held only for the **browser session** — a full page refresh starts a fresh build, and the next Save will prompt for a name again. To return to an existing build, use **Load** or open the order from the Orders list. See [Chapter 16](16-chapter-roadmap-known-gaps-and-glossary.md).

### 7.3 Loading a saved build

**Load** opens a dialog listing saved orders with their thumbnail, name, ID, status, and date. Selecting one restores the full scene: vehicle, body color, time of day, background, every light and upfit, the flash pattern, and the door/trunk state. Any item that no longer exists in the catalog is skipped rather than blocking the load.

### 7.4 The configure-to-save journey

```mermaid
flowchart TB
    Open(["Builder opens"]) --> Veh["Pick / confirm vehicle"]
    Veh --> Scene["Set color, scene, time of day"]
    Scene --> Equip{"How to equip?"}
    Equip -->|Fast| Tmpl["Apply a build template (top-right)"]
    Equip -->|Manual| Lights["Add lights & upfits by zone"]
    Tmpl --> Preview["Simulate flash pattern · adjust"]
    Lights --> Preview
    Preview --> Save["Save → name the build (first time)"]
    Save --> Order(["Order created / updated"])
    Order --> More["Autosave keeps it current; Load to return later"]
```

---

## 8. Runbook — Configure and save an order as a user

> **Runbook:** From an empty builder to a named, saved order.

1. **Open the builder.** Arrive via the Start Wizard's **Continue** button or by opening the builder from the dashboard. If you used the wizard, your chosen vehicle and build tier are already loaded.
2. **Confirm the vehicle.** In the bottom-left overlay, open **Vehicle** and confirm or change the base vehicle. Wait for the model to finish loading.
3. **Set the look.** Use **Color** to paint the body (swatch or custom hex → **Apply**), then **Time** and **Scene** to set the environment. A loading overlay appears briefly while lighting changes.
4. **Equip the vehicle.** Either:
   - **Fast path:** open the **Build selector** (top-right), choose a build and tier, and press **Apply Build**; or
   - **Manual path:** open the **Lights** tab, tap zones to add lights (or **Install Defaults**), then switch to the **Upfits** tab and add equipment. Use the **Doors**/**Trunk** toggles to place and inspect interior items.
5. **Preview the lights.** In the **Lights** tab footer, pick a pattern (Code 3, Pursuit, Cruise, or Scene) and press **Simulate**. Use **Mute** if you do not want the siren audio. Press **Stop** when done.
6. **Capture a view (optional).** Frame the vehicle (rotate/pan/zoom), then press **Screenshot** in the top bar to download a PNG.
7. **Save.** Press **Save**. On the first save, enter a descriptive name (e.g. "Riverside PD — Unit 04") and confirm. The indicator shows **Saved**, and the order name appears as a chip next to the logo.
8. **Keep working.** Further changes autosave to the same order. To resume later, return via **Load** or open the order from the Orders list.

---

## See also
**How this is built →** [Chapter 06 — The 3D Builder Engine](06-chapter-3d-builder-engine.md) · [Chapter 07 — Light System & Flash Patterns](07-chapter-light-system-and-flash-patterns.md) · [Chapter 10 — Frontend Application & Routing](10-chapter-frontend-application-and-routing.md)

- [Chapter 02 — Business Logic & Workflow Flows](02-chapter-business-logic-and-workflow-flows.md) — what happens to a saved configuration once it becomes a tracked order.
- [Chapter 04 — Tracking, Engineer & Dashboards](04-chapter-tracking-engineer-and-dashboards.md) — where a saved order goes next in the build pipeline.
- [Chapter 06 — The 3D Builder Engine](06-chapter-3d-builder-engine.md) — the technical implementation of the configurator described here.
- [Chapter 07 — Light System & Flash Patterns](07-chapter-light-system-and-flash-patterns.md) — how the patterns, colors, and audio work under the hood.
- [Chapter 16 — Roadmap, Known Gaps & Glossary](16-chapter-roadmap-known-gaps-and-glossary.md) — the demo RFP flow, the preset stub, and session-only order tracking noted here.
