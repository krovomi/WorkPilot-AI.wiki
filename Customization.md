# Customization

> 🌍 **English translation is auto-generated on release.** See the [French version](Customization.fr) for the current complete page.

Themes, languages, command palette, keyboard shortcuts, and custom layouts.

<!-- AUTOGEN:NARRATIVE:START -->
## Customization

WorkPilot AI adapts across several layers, from how work is organized to how the interface looks and feels.

**Engine and execution.** Provider, model and effort level can be changed per task, even mid-task, since each provider's capabilities are declared in `capabilities/providers.yaml`. Beyond single tasks, **Mission Control auto-compose** suggests a crew of agents mixing providers and models filtered by capability, priced by the Cost Intelligence catalog, with a cheaper crew option under a budget. **Best-of-N** builds a task on 2–4 engines and keeps the best result. Several accounts per provider can be registered, each with its own default and optional monthly budget, and failover order between them is user-defined.

**Workflow and governance.** Each task kind follows its own workflow (bug, investigation, refactor, hotfix…), and `workpilot.policy.yaml` lets a project set allowed working hours, forbidden/review-required files, token budgets, and approval tiers (N0–N3) — the policy can only be made stricter, never loosened.

**Interface.** The UI ships with 7 color themes (light and dark) plus a theme editor, full English/French localization with language-aware date and time formats, and a customizable menu: pages can be dragged between spaces, pins reordered, a "Labo" groups experimental views, and unused pages can be hidden after 30 days. On a team server, menu layout follows the user across devices.

**Boards and reporting.** The Kanban/agile board supports custom swimlanes (by sprint, sub-project, priority, type, source or parent), labels, saved views, quick filters, and configurable auto-archive (7/14/30 days).

| Layer | Customizable via |
|---|---|
| AI engine | Provider/model/effort per task, Mission Control crews, Best-of-N |
| Governance | `workpilot.policy.yaml`, approval tiers |
| Look | 7 themes, theme editor, language |
| Navigation | Draggable menu, pins, Labo |
| Board | Swimlanes, labels, saved views, filters |

Customization choices are never silent: policy and approval settings can tighten but not weaken enforced controls, keeping personalization from undermining review guarantees.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Advanced features](Advanced-Features)
