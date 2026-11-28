# Customization

> 🌍 **English translation is auto-generated on release.** See the [French version](Customization.fr) for the current complete page.

Themes, languages, command palette, keyboard shortcuts, and custom layouts.

<!-- AUTOGEN:NARRATIVE:START -->
Customization

WorkPilot AI lets teams adapt both how the app looks and how agents behave, without touching code.

## Interface

The desktop app follows one UI charter across every module, with seven color themes available in light and dark variants plus a built-in theme editor. The interface is fully available in English and French, and dates, times and date pickers follow the app's chosen language rather than the OS region (e.g. `28/11/2026, 14:30` in French vs. `11/28/2026, 02:30 PM` in English).

Navigation is personal: the sidebar is a rail of spaces, and pages can be dragged onto a different space, pinned, or reordered either directly or via a "Customize the menu" keyboard action. The menu itself is resizable, and a "My menu" view keeps pinned and recent pages together. Experimental views (marked with a flask icon) live in a separate **Labo** area that can be hidden entirely with one button. A command palette (Ctrl+K or `/`) finds any page by name, group or keyword.

## Agents and AI providers

Behavior is configurable per task, not just globally:

| Customization | Scope |
|---|---|
| Provider, model, effort | Per task, changeable even mid-task |
| AI account | Per project or per Kanban card |
| Guardrails (`workpilot.policy.yaml`) | Allowed hours, forbidden/review-required files, token budgets |
| Learned preferences | Coding style, rejected review findings, memory notes |

The **Personal coach** learns a developer's coding style from git history and lint configuration and feeds those preferences to the coder and QA fixer. The **AI PR review** downgrades, then stops raising, categories of findings a project repeatedly rejects — except security and critical findings, which are never suppressed. Shared memory (the Obsidian-based vault) lets lessons be pinned, forgotten or restored, and provider-agnostic **skills** packs extend what agents know how to do.

## Policy and governance

`workpilot.policy.yaml` is the versioned, code-reviewed source of truth for guardrails — allowed hours, sensitive paths and budgets — enforced identically across every provider and Swarm wave; an invalid policy file pauses every task rather than failing open.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Advanced features](Advanced-Features)
