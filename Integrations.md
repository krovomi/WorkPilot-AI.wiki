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

WorkPilot AI connects to the services teams already use for issue tracking, source control, and extensibility, so a Kanban task can originate from — and report back to — existing workflows rather than living in isolation.

### Issue trackers and forges

| Platform | Capabilities |
|----------|-------------|
| **GitHub** | Import issues, AI investigation, PR review, batch review wizard, auto-PR creation |
| **GitLab** | Issue and merge request management with AI severity categorization |
| **Azure DevOps** | Work item import, PR review, batch operations — the PR details view falls back to placeholder data when the Azure DevOps call fails (experimental) |
| **Linear** | Bulk issue import with team/project filtering |
| **Jira** | Issue management integration |

GitHub integration goes beyond import: once a task's pull request is open, the card keeps following it — a red CI check or an unresolved review thread is routed to the QA fixer in the task's own worktree, and the resulting commit is checked (no skipped or deleted tests, no CI file edits) before being pushed, never forced or merged automatically. A failure that's already red on the base branch is reported as such rather than claimed as fixed.

### Extensibility

| Feature | Description |
|---------|-------------|
| **MCP Marketplace** | Browse, install, and configure Model Context Protocol servers |
| **Custom MCPs** | Host your own MCP servers with local authentication; each server's tools are pinned to a fingerprint of what the model reads — a new tool or a changed description requires your explicit approval, and a description that reads like a hidden instruction asks for extra confirmation |
| **Windsurf** | IDE integration via the Connect protocol |
| **Board over MCP** | The `workpilot-board` MCP server exposes the project's Kanban (cards, specs, backlog, roadmap, ideas) to Claude Code, Codex, Gemini CLI, GitHub Copilot, Cursor, Claude Desktop, Windsurf, and OpenCode; in server mode the same tools are reachable over HTTP with a personal access token. Starting a build, approving a plan, and merging always stay with you |

Together, these integrations let agents read context from where work already happens and hand control back at the points — approval, merge — that stay human.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [AI providers](AI-Providers)
