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

WorkPilot AI connects to the services a team already uses, both to pull work in and to push results back out.

**Forges and trackers.** GitHub, GitLab, Azure DevOps, Bitbucket Cloud, Jira and Linear are supported for importing issues, investigating them, and reviewing pull requests. Several accounts per forge can be registered once, with each project choosing its own and reading the repository of its own git remotes. GitHub triage compares issues by meaning using Hugging Face embeddings.

**PR review that learns.** Findings from AI PR review can be accepted, rejected or marked not applicable, with a reason. A category of remark the project keeps rejecting is downgraded and eventually stops being raised, across every provider — security and critical findings are the exception and are never suppressed. A per-project view shows acceptance rate by category and can reset a learned rule; on a server project, a member's rejection waits for the project owner's confirmation.

**Automations and CI/CD.** Events such as a labelled issue, a red CI run, a time of day, or a production incident can be turned into a draft Kanban card. CI/CD Triggers can start a pipeline (GitHub Actions, GitLab CI, Azure Pipelines, Jenkins) when a task's PR opens or merges, then watch the deployment's health and metrics, offering or starting a rollback, an incident report, a notification, and on request a revert PR.

**MCP.** An MCP marketplace and custom MCP servers are supported, with pinned tool descriptions and a daily-rechecked security score per catalog server; low-score servers can run confined in the OS sandbox. The `workpilot-board` MCP server exposes the Kanban to Claude Code, Codex, Gemini CLI, Copilot, Cursor and others.

**Notifications.** Slack, Teams, Discord, Google Chat, webhooks, ntfy and Telegram are supported notification channels.

| Area | Examples |
|---|---|
| Forges/trackers | GitHub, GitLab, Azure DevOps, Bitbucket, Jira, Linear |
| CI/CD | GitHub Actions, GitLab CI, Azure Pipelines, Jenkins |
| MCP | Marketplace, custom servers, `workpilot-board` |
| Notifications | Slack, Teams, Discord, Google Chat, webhooks, ntfy, Telegram |
<!-- AUTOGEN:NARRATIVE:END -->

## Bitbucket Cloud and several forge accounts

**Bitbucket Cloud** is a forge like the others for a local project: issues and pull request views, Bitbucket Pipelines in the CI loop, and the task's PR opened by the backend. Its token is encrypted in `.workpilot/.env`, masked to the interface, and only ever sent to api.bitbucket.org. Design: [bitbucket.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/bitbucket.md).

**Several accounts per forge**: GitHub, GitLab, Azure DevOps and Bitbucket accounts are registered once for the app, tokens encrypted in the main process, and each project names its own in its `.workpilot/.env`. Each project reads its issues, PRs and pipelines from the repository of its own git remotes; an empty repository, or one that is none of the remotes, is flagged with the right one a click away. Design: [forge-accounts.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/forge-accounts.md), [forge-repositories.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/forge-repositories.md).

---

➡️ Continue: [AI providers](AI-Providers)
