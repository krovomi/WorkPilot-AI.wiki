# Customization

> 🌍 **English translation is auto-generated on release.** See the [French version](Customization.fr) for the current complete page.

Themes, languages, command palette, keyboard shortcuts, and custom layouts.

<!-- AUTOGEN:NARRATIVE:START -->
## Customization

WorkPilot AI is built to be adapted to a team's stack, workflow and provider choices rather than used as a fixed pipeline.

**AI providers and effort.** Every task can use a different provider, model and effort level, even mid-task. Supported engines span Anthropic Claude (subscription or API), OpenAI, Google Gemini, Grok, Mistral, DeepSeek, GitHub Copilot, Windsurf, local models (Ollama, LM Studio, llama.cpp) and agent CLIs (Codex, OpenCode, Antigravity, pi, Hermes). What each provider can do is declared in `capabilities/providers.yaml`. Multiple accounts per provider can be registered so the next one takes over at a rate limit.

**Workflow per task kind.** Each kind of Kanban task (bug, investigation, refactor, hotfix…) runs its own declarative workflow, so behavior like reproducing a bug before fixing it, writing a report with no code, or requiring an independent review can differ by task type.

**Build strategy.** Per task, you can enable goal mode (a command decides when it's done), cross review by a second engine, Best-of-N (building the same task 2–4 times on different engines and picking the best), automatic splitting of large tasks into stacked PRs, and multi-repo changes.

**Look and feel.** Seven color themes (light and dark) plus a theme editor, and a full English/French interface via `react-i18next`.

**Extensibility.** An MCP marketplace and custom MCP servers with pinned tool descriptions, provider-agnostic skills packs, and integrations with GitHub, GitLab, Azure DevOps, Jira and Linear. Automations turn events (a labelled issue, a red CI build, a schedule) into draft cards, and CI/CD triggers can kick off pipelines on PR open or merge.

| Area | Customizable via |
|---|---|
| Engine | Provider, model, effort — per task, changeable mid-task |
| Process | One workflow per task kind, goal mode, cross review, Best-of-N |
| Appearance | 7 themes + editor, English/French |
| Extensions | MCP servers, skills packs, forge/tracker integrations, automations |

Configuration details and environment variables: [docs/CONFIGURATION.md](../docs/CONFIGURATION.md).
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Advanced features](Advanced-Features)
