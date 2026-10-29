# Customization

> 🌍 **English translation is auto-generated on release.** See the [French version](Customization.fr) for the current complete page.

Themes, languages, command palette, keyboard shortcuts, and custom layouts.

<!-- AUTOGEN:NARRATIVE:START -->
Customization lets you reshape how WorkPilot AI looks and feels without touching its agent pipeline.

## Visual identity

The app ships with **7 color themes** — Default, Dusk, Lime, Ocean, Retro, Neo, and Forest — each available in light and dark variants. For users who want something more specific, the **Custom Theme Editor** provides a live-preview color picker with export and import, so a palette can be shared or reused across machines.

## Language

WorkPilot AI ships a **bilingual UI**, with the full interface available in both French and English. This isn't partial coverage: every visible string in the app is routed through `react-i18next`, so switching languages never leaves untranslated fragments behind.

## Navigation and extensibility

| Feature | What it does |
|---|---|
| Command Palette | Keyboard-driven, fuzzy-search access to all features |
| Plugin Marketplace | Browse and install community plugins |

The Command Palette is meant to make every feature reachable without mousing through menus, while the Plugin Marketplace opens the app up to community-built extensions beyond what ships by default.

## Where this fits

These customization options are cosmetic and ergonomic — they change how you interact with WorkPilot AI, not what the agents are allowed to do. Deeper, functional customization (which provider and model a task phase uses, which workflow a task kind runs, which subagents join a build) lives in the Task Engine, Declarative Workflows, and Subagents areas rather than here.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Advanced features](Advanced-Features)
