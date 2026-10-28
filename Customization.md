# Customization

> 🌍 **English translation is auto-generated on release.** See the [French version](Customization.fr) for the current complete page.

Themes, languages, command palette, keyboard shortcuts, and custom layouts.

<!-- AUTOGEN:NARRATIVE:START -->
Customization lets you shape both the workspace itself and how the agent pipeline runs on your behalf.

## Appearance and workflow

| Area | What you can change |
|---|---|
| **Color themes** | 7 built-in themes — Default, Dusk, Lime, Ocean, Retro, Neo, Forest — each with light and dark variants |
| **Custom Theme Editor** | Build your own theme with a live-preview color picker, then export or import it |
| **Language** | Full bilingual interface (English and French), switchable in settings |
| **Command Palette** | Keyboard-driven, fuzzy-searchable access to every feature |
| **Plugin Marketplace** | Browse and install community plugins to extend the app |

## Per-task engine control

Beyond visuals, WorkPilot lets you tune *how* a task is executed:

- **Hot-Swap LLM** — change provider, model, or reasoning effort mid-task; the next turn resumes on the new engine with context replayed.
- **Honest Effort** — each provider (Claude, OpenAI/Codex, Gemini, Grok, DeepSeek, Mistral, Copilot, Ollama, pi, Antigravity) receives the effort level mapped to its own scale; the picker and task log show what the model actually got, and a model that refuses the setting simply continues without it.
- **Resolved Profile Preview** — before a build starts, the task detail modal shows exactly which phases your current effort setting bought, and what the next level up would add.
- **Declarative Workflows** — builds are described as phases in `workflows/<name>/workflow.yaml`, resolved against your effort level, the provider's capabilities, and the files the task touches.
- **Per-Phase Re-run** — redo planning, coding, or validation on demand without restarting the whole task.

## Provider and account setup

Multiple AI providers can be configured side by side, with multi-account switching so WorkPilot automatically moves to a backup profile when one hits a rate limit. Saved keys and tokens never appear in the interface in full — only masked — and a key is only ever sent to the base URL it was registered for.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Advanced features](Advanced-Features)
