# Customization

> 🌍 **English translation is auto-generated on release.** See the [French version](Customization.fr) for the current complete page.

Themes, languages, command palette, keyboard shortcuts, and custom layouts.

<!-- AUTOGEN:NARRATIVE:START -->
## Customization

WorkPilot AI's customization spans how the app looks, how the build pipeline behaves, and which AI engine does the work — all configurable per project or per task.

**Appearance and interface**
Seven light/dark color themes plus a theme editor cover the whole UI. The menu rail is personal: drag pages between spaces, reorder pins, or use "Customize the menu" from the keyboard, and resize it with the mouse. The command palette (`Ctrl+K` or `/`) finds any page by name, group or keyword. The interface is fully bilingual (English/French) via `react-i18next`.

**AI providers, per project or per task**
Provider, model and reasoning effort can be changed per task, even mid-task. Multiple accounts can be registered per provider, with a default account and per-project or per-card pinning, plus an ordered automatic-failover chain across accounts and providers.

| Provider | Sign-in |
|---|---|
| Anthropic Claude | Claude Code sign-in or API profile |
| OpenAI | API key or signed-in Codex CLI |
| Google Gemini | API key or Gemini CLI |
| Grok, Mistral, DeepSeek | API key |
| GitHub Copilot | GitHub sign-in |
| OpenRouter, Hugging Face | API key (gateway to many models) |
| Local models | Ollama, LM Studio, llama.cpp |
| Agent CLIs | Codex, OpenCode, Antigravity, pi, Hermes |

**Governance and policy**
`workpilot.policy.yaml` is a versioned, layered policy: allowed working hours in a given time zone, forbidden or review-required files, token budgets per hour and per task, and circuit-breaker limits — enforced for every agent on every provider. Approval tiers (N0–N3) determine which pull requests merge automatically versus waiting for human review, and this policy can only be tightened by a project, never loosened silently.

**Agent memory and learned conventions**
A shared Obsidian-vault memory lets agents learn and apply project-specific lessons, and a personal coach learns individual coding style from git history. Review feedback (accept/reject findings) teaches the PR reviewer which kinds of remarks to stop raising for a given project.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Advanced features](Advanced-Features)
