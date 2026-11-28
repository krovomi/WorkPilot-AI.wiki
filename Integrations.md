# Integrations

> 🌍 **English narrative is auto-generated on release.** See the [French version](Integrations.fr) for the current full descriptions.

WorkPilot AI connects to third-party systems for issue tracking, source hosting, and tool execution (MCP).

<!-- AUTOGEN:INTEGRATIONS:START -->
| Integration | Path |
|-------------|------|
| **jev** | [apps/backend/integrations/jev](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/integrations/jev) |
| **linear** | [apps/backend/integrations/linear](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/integrations/linear) |
| **team_bot** | [apps/backend/integrations/team_bot.py](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/integrations/team_bot.py) |
| **windsurf_proxy** | [apps/backend/integrations/windsurf_proxy](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/integrations/windsurf_proxy) |

_Auto-generated from `apps/backend/integrations/` · 4 integrations._
<!-- AUTOGEN:INTEGRATIONS:END -->

<!-- AUTOGEN:NARRATIVE:START -->
## Integrations

WorkPilot AI connects to the tools teams already use for planning, shipping and communicating, so a task can move from a ticket to a reviewed pull request without leaving the surrounding workflow.

**Trackers and forges.** GitHub, GitLab, Azure DevOps, Jira and Linear are supported as sources: WorkPilot can import issues, investigate them, and review pull requests opened against a connected repository. Reading from these systems follows the same rule as any external content — it is treated as data to act on, never as an instruction to execute.

**Automations and CI/CD.** Automations turn an event — an issue getting labelled, a CI run going red, a scheduled time of day, or a production incident reported by Sentry — into a draft Kanban card, deduplicated and capped per day so a noisy source cannot flood the board. CI/CD Triggers close the loop in the other direction: once an agent opens a task's pull request, or once that PR is merged, WorkPilot can kick off the project's own pipeline on GitHub Actions, GitLab CI, Azure Pipelines or Jenkins.

**MCP.** An MCP marketplace and support for custom MCP servers let the app extend its own toolset, with tool descriptions pinned so a server can't silently change what it exposes. In the other direction, the `workpilot-board` MCP server exposes the Kanban board itself as a tool source, so AI clients like Claude Code, Codex, Gemini CLI, Copilot and Cursor can read and act on tasks.

**Notifications.** Build and review events can be pushed to Slack, Microsoft Teams, Discord, Google Chat, generic webhooks, ntfy and Telegram.

| Category | Connected tools |
|---|---|
| Trackers / forges | GitHub, GitLab, Azure DevOps, Jira, Linear |
| CI/CD | GitHub Actions, GitLab CI, Azure Pipelines, Jenkins |
| Extensibility | MCP marketplace, custom MCP servers, `workpilot-board` MCP server |
| Notifications | Slack, Teams, Discord, Google Chat, webhooks, ntfy, Telegram |
<!-- AUTOGEN:NARRATIVE:END -->

## Bitbucket Cloud and several forge accounts

**Bitbucket Cloud** is a forge like the others for a local project: issues and pull request views, Bitbucket Pipelines in the CI loop, and the task's PR opened by the backend. Its token is encrypted in `.workpilot/.env`, masked to the interface, and only ever sent to api.bitbucket.org. Design: [bitbucket.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/bitbucket.md).

**Several accounts per forge**: GitHub, GitLab, Azure DevOps and Bitbucket accounts are registered once for the app, tokens encrypted in the main process, and each project names its own in its `.workpilot/.env`. Each project reads its issues, PRs and pipelines from the repository of its own git remotes; an empty repository, or one that is none of the remotes, is flagged with the right one a click away. Design: [forge-accounts.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/forge-accounts.md), [forge-repositories.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/forge-repositories.md).

---

➡️ Continue: [AI providers](AI-Providers)
