# NextGen Upfitters — Official Documentation

This is the official documentation set for the **NextGen Upfitters** platform — a B2B
emergency-vehicle upfitting platform where customers configure emergency-vehicle lighting and
equipment in a 3D builder, place orders, and track the physical build to completion.

It is a complete handover reference: detailed enough for a team to operate, maintain, and
extend the platform — covering the business model, every user workflow, the system
architecture, the backend API, the data model, and operations.

---

## Two tracks

The set is organized **business-first** into two parts that you can read independently:

- **Part A — Business & Workflows (00–04):** non-technical, self-contained, no code. What the
  platform does, who the actors are, and how every workflow behaves (roles, status
  transitions, component lifecycle, time tracking, quote/money logic).
- **Part B — Technical Reference (05–16):** for engineers. Architecture, the 3D builder, the
  backend API, data model, auth, integrations, deployment.

Part A answers **what & why**; Part B answers **how**. Each Part A chapter links to its Part B
implementation; each Part B chapter links back to its Part A rationale.

## Reading paths

| You are… | Read |
|----------|------|
| **An owner / product / operations reader** | Part A: **00 → 04** |
| **An engineer joining the team** | **00** for context, then Part B: **05 → 16** |
| **Everyone** | Start at **00 — Executive Overview** |

---

## Chapter map

### Part A — Business & Workflows
| # | Chapter | Synopsis |
|---|---------|----------|
| 00 | [Executive Overview](00-chapter-executive-overview.md) | What the platform is, who it serves, the end-to-end story. |
| 01 | [Actors, Roles & Permissions](01-chapter-actors-roles-and-permissions.md) | The three actors and what each can/can't do, in business terms. |
| 02 | [Business Logic & Workflow Flows](02-chapter-business-logic-and-workflow-flows.md) | Every domain workflow as a plain-language logic flow + diagrams. |
| 03 | [The Configurator Experience](03-chapter-the-configurator-experience.md) | The 3D builder, RFP flow, and landing wizard from the user's view. |
| 04 | [Tracking, Engineer & Dashboards](04-chapter-tracking-engineer-and-dashboards.md) | Customer tracking, engineer workboard, role-aware dashboards. |

### Part B — Technical Reference
| # | Chapter | Synopsis |
|---|---------|----------|
| 05 | [System Architecture](05-chapter-system-architecture.md) | Whole-system topology: frontend, backend, DB, integrations. |
| 06 | [The 3D Builder Engine](06-chapter-3d-builder-engine.md) | The three-layer Three.js builder, asset loading, lifecycle. |
| 07 | [Light System & Flash Patterns](07-chapter-light-system-and-flash-patterns.md) | Emissive LEDs, zones, the four flash patterns, audio. |
| 08 | [Assets & Configuration](08-chapter-assets-and-configuration.md) | GLB/HDRI assets and the vehicle/light/build config JSON schemas. |
| 09 | [Backend Architecture & API Reference](09-chapter-backend-architecture-and-api-reference.md) | `?task=` routing, request lifecycle, full endpoint reference. |
| 10 | [Frontend Application & Routing](10-chapter-frontend-application-and-routing.md) | Next.js routes, nav shell, middleware gating, API client. |
| 11 | [Order & Job Lifecycle (Technical)](11-chapter-order-and-job-lifecycle-technical.md) | `Order` class, component seeding, timers, auto-completion. |
| 12 | [Data Model & Database](12-chapter-data-model-and-database.md) | MySQL tables, relationships, enums (inferred from queries). |
| 13 | [Authentication & Authorization](13-chapter-authentication-and-authorization.md) | Signup/login/Google, JWT, password reset, roles, route gating. |
| 14 | [Integrations](14-chapter-integrations.md) | Odoo CRM, AWS S3, Google OAuth, email. |
| 15 | [Deployment & Operations](15-chapter-deployment-and-operations.md) | Local setup, build/run, environments, ops runbooks. |
| 16 | [Roadmap, Known Gaps & Glossary](16-chapter-roadmap-known-gaps-and-glossary.md) | State of the system, known-gaps register, shared glossary. |
