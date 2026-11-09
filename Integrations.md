# Integrations

> 🌍 **English narrative is auto-generated on release.** See the [French version](Integrations.fr) for the current full descriptions.

WorkPilot AI connects to third-party systems for issue tracking, source hosting, and tool execution (MCP).

<!-- AUTOGEN:INTEGRATIONS:START -->
| Integration | Path |
|-------------|------|
| **azure_devops** | [apps/backend/integrations/azure_devops](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/integrations/azure_devops) |
| **jev** | [apps/backend/integrations/jev](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/integrations/jev) |
| **linear** | [apps/backend/integrations/linear](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/integrations/linear) |
| **team_bot** | [apps/backend/integrations/team_bot.py](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/integrations/team_bot.py) |
| **windsurf_mcp** | [apps/backend/integrations/windsurf_mcp.py](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/integrations/windsurf_mcp.py) |
| **windsurf_proxy** | [apps/backend/integrations/windsurf_proxy](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/integrations/windsurf_proxy) |

_Auto-generated from `apps/backend/integrations/` · 6 integrations._
<!-- AUTOGEN:INTEGRATIONS:END -->

<!-- AUTOGEN:NARRATIVE:START -->
## Integrations

WorkPilot AI connects to the tools teams already use for tracking work, running pipelines, and getting notified.

**Issue trackers and forges.** GitHub, GitLab, Azure DevOps, Jira and Linear are supported as sources of work: an issue can be imported, investigated, and turned into a task, and WorkPilot can review pull requests opened against a connected repository. Connector code for Jira and Azure DevOps lives in the shared Python layer (`src/`), alongside a Linear API key setting for task sync and GitLab token/instance URL settings for self-hosted or cloud GitLab.

**Automations and CI/CD.** Automations turn an external event — an issue gaining a label, a red build on the base branch, or a scheduled time of day — into a draft Kanban card, deduplicated and capped per day; a PR opened by someone else only receives review comments, never a published rule. CI/CD Triggers go the other direction, kicking off your own pipeline (GitHub Actions, GitLab CI, Azure Pipelines, Jenkins) when an agent opens a task's pull request or when that PR is merged.

**MCP.** An MCP marketplace and support for custom MCP servers let external tools and data sources reach the agents, with tool descriptions pinned so a server can't silently change what it exposes. The `workpilot-board` MCP server works the other way: it exposes a project's Kanban board to external AI clients — Claude Code, Codex, Gemini CLI, Copilot, Cursor, and others.

**Notifications.** Build and review events can be pushed to Slack, Microsoft Teams, Discord, Google Chat, generic webhooks, ntfy, and Telegram.

| Category | Examples |
|---|---|
| Trackers / forges | GitHub, GitLab, Azure DevOps, Jira, Linear |
| Automation triggers | Labeled issue, red CI, scheduled time |
| CI/CD pipelines | GitHub Actions, GitLab CI, Azure Pipelines, Jenkins |
| Extensibility | MCP marketplace, custom MCP servers, `workpilot-board` MCP server |
| Notifications | Slack, Teams, Discord, Google Chat, webhooks, ntfy, Telegram |

Relevant environment variables (`LINEAR_API_KEY`, `GITLAB_TOKEN`, `GITLAB_INSTANCE_URL`, and others) are set in `.env-files/.env` and documented in the Configuration guide.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [AI providers](AI-Providers)
