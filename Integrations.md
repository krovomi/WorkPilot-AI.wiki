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

WorkPilot AI connects to the services a team already uses, rather than requiring a separate ticketing or review workflow.

**Forges and trackers**: GitHub, GitLab, Azure DevOps, Bitbucket Cloud, Jira and Linear can all be used to import issues, investigate them, and have WorkPilot review pull requests. Multiple accounts per forge can be registered once and reused across projects, with each project reading the repository tied to its own git remotes; GitHub triage further compares issues by meaning using Hugging Face embeddings.

**AI PR review that learns**: reviewers can accept, reject, or mark findings as not applicable, with a reason. A category of remark that gets rejected repeatedly is downgraded and eventually stops being raised — across every provider and in future reviews — except for security and critical findings, which are never suppressed. A per-project view shows acceptance rates by category, lets you reset a learned rule, and writes the result to `.workpilot/review-conventions.md`. On a team server, a member's rejection requires the project owner's confirmation.

**Automations and CI/CD**: events such as a labelled issue, a red CI build, a scheduled time, or a production incident (via Sentry) can turn into a draft card automatically. CI/CD triggers can kick off pipelines (GitHub Actions, GitLab CI, Azure Pipelines, Jenkins) when a task's PR opens or merges, then watch the resulting deployment's health and metrics, offering or starting a rollback, an incident report, and optionally a revert PR.

**MCP**: an MCP marketplace and custom MCP servers are supported, with pinned tool descriptions, a security score per catalog server, daily re-checks, and project-level install restrictions. Low-scoring servers can run confined in the OS sandbox. The `workpilot-board` MCP server exposes the Kanban board to Claude Code, Codex, Gemini CLI, Copilot, Cursor and others.

**Notifications**: Slack, Teams, Discord, Google Chat, webhooks, ntfy and Telegram.

| Category | Examples |
|---|---|
| Forges/trackers | GitHub, GitLab, Azure DevOps, Bitbucket, Jira, Linear |
| CI/CD | GitHub Actions, GitLab CI, Azure Pipelines, Jenkins |
| Notifications | Slack, Teams, Discord, Google Chat, webhooks, ntfy, Telegram |
| Extensibility | MCP marketplace, custom MCP servers |
<!-- AUTOGEN:NARRATIVE:END -->

## Bitbucket Cloud and several forge accounts

**Bitbucket Cloud** is a forge like the others for a local project: issues and pull request views, Bitbucket Pipelines in the CI loop, and the task's PR opened by the backend. Its token is encrypted in `.workpilot/.env`, masked to the interface, and only ever sent to api.bitbucket.org. Design: [bitbucket.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/bitbucket.md).

**Several accounts per forge**: GitHub, GitLab, Azure DevOps and Bitbucket accounts are registered once for the app, tokens encrypted in the main process, and each project names its own in its `.workpilot/.env`. Each project reads its issues, PRs and pipelines from the repository of its own git remotes; an empty repository, or one that is none of the remotes, is flagged with the right one a click away. Design: [forge-accounts.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/forge-accounts.md), [forge-repositories.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/forge-repositories.md).

---

➡️ Continue: [AI providers](AI-Providers)
