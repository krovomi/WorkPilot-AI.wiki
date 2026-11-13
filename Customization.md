# Customization

> 🌍 **English translation is auto-generated on release.** See the [French version](Customization.fr) for the current complete page.

Themes, languages, command palette, keyboard shortcuts, and custom layouts.

<!-- AUTOGEN:NARRATIVE:START -->
## Customization

WorkPilot AI adapts to the provider you use, the stack you build on, and the rules your team wants enforced — without changing the core pipeline.

**AI providers and models.** Nothing is locked to one vendor: connect Anthropic Claude (subscription sign-in or API profile), OpenAI, Google Gemini, Grok, Mistral, DeepSeek, GitHub Copilot, Windsurf, local models (Ollama, LM Studio, llama.cpp), or agent CLIs (Codex, OpenCode, Antigravity, pi, Hermes). Provider, model and effort can be set per task, and even changed mid-task. Several accounts per provider can be registered, and when one hits its rate limit the next takes over automatically.

**Per-phase tuning.** Each task carries its own provider × model × effort for every phase (spec, planning, coding, QA), so a cheap model can draft a plan while a stronger one codes it.

**Workflow and task type.** There's one declarative workflow per kind of task — bug, feature, investigation, refactor, hotfix — each with its own guarantees (e.g. a bug is reproduced before it's fixed, a refactor may be barred from touching tests).

**Guardrails as code.** A versioned policy applies in layers — global defaults, then `workpilot.policy.yaml`, then a project's own `.workpilot/guardrails.*` — and a layer can only add restrictions, never weaken ones above it.

**Look and feel.** Seven color themes (light and dark) plus a theme editor, and a full English/French interface.

| Customization axis | Where it's set |
|---|---|
| Provider / model / effort | Per task, per phase, mid-task |
| Behavior rules | `workpilot.policy.yaml`, `.workpilot/guardrails.*` |
| Task handling | Workflow per task kind (`workflows/`) |
| Appearance | Theme picker + editor, language (en/fr) |

Configuration variables and provider defaults are documented in `docs/CONFIGURATION.md`.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Advanced features](Advanced-Features)
