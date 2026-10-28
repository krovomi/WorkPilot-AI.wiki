# Customization

> 🌍 **English translation is auto-generated on release.** See the [French version](Customization.fr) for the current complete page.

Themes, languages, command palette, keyboard shortcuts, and custom layouts.

<!-- AUTOGEN:NARRATIVE:START -->
## Customization

WorkPilot AI's look and workflow can be adapted to personal taste without touching the agent pipeline itself.

### Visual customization

The app ships with **7 color themes** — Default, Dusk, Lime, Ocean, Retro, Neo, and Forest — each with light and dark variants. Users who want something beyond the presets can use the **Custom Theme Editor**, which offers a color picker with live preview, plus export and import of theme definitions for sharing or backup.

### Language

The interface is **fully bilingual** (French and English), driven end-to-end by `react-i18next`: every visible string resolves through a translation key rather than hard-coded text, so the two languages stay in lockstep as features are added.

### Navigation and extensibility

| Feature | What it does |
|---|---|
| **Command Palette** | Keyboard-driven, fuzzy-search access to all app features |
| **Plugin Marketplace** | Browse and install community-built plugins |

### Where this fits in the bigger picture

Customization is deliberately scoped to presentation and ergonomics — it doesn't touch how agents plan, code, or validate. Deeper per-task configuration (which provider, model, and reasoning effort run each phase) lives in the task engine rather than the Customization surface, and is covered separately. Likewise, the **Skills System** lets you extend agent capabilities with provider-agnostic packs, but that's an agent-capability concern, not a UI customization one.

In short, Customization covers *how the app looks and feels to you*, while the rest of WorkPilot AI's configurability — providers, workflows, effort levels — is handled through dedicated settings elsewhere in the product.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Advanced features](Advanced-Features)
