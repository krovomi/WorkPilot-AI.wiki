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
Integrations extend WorkPilot AI beyond its own repository into the forges, trackers, and tools teams already use.

### Issue trackers and forges

| Platform | Capabilities |
|----------|---------------|
| **GitHub** | Import issues, AI investigation, PR review, batch review wizard, auto-PR creation |
| **GitLab** | Issue and merge request management with AI severity categorization |
| **Azure DevOps** | Work item import, PR review, batch operations — the PR details view (file list, diff stats) is experimental and falls back to placeholder data when the Azure DevOps call fails |
| **Linear** | Bulk issue import with team/project filtering |
| **Jira** | Issue management integration |

On the delivery side, the PR Follow-Through feature keeps a card actively driving its GitHub pull request after it is opened: a red check or an unresolved review thread routes back to the QA fixer in the task's worktree, and commits are checked (no skipped or deleted tests, no edited CI) before being pushed — never force-pushed, never merged automatically.

### Model Context Protocol

WorkPilot ships an **MCP Marketplace** for browsing, installing, and configuring MCP servers, plus support for **custom MCP servers** with their own local authentication. The backend's own MCP servers follow the MCP 2026-07-28 spec while still serving older clients: long-running verification tools come back as cancellable, pollable tasks, and any installed server that attaches a view renders it sandboxed in the task panel.

### IDE and automation

**Windsurf** integration connects the Windsurf IDE via its Connect protocol. Automations turn external events — a labelled GitHub issue, a red CI run on the base branch, a schedule — into draft Kanban cards, deduplicated and capped per day; a rule only creates a card, it never merges, pushes, or comments on its own.

### Trust boundary

Per the project's security rules, any content pulled in through these integrations (issue text, PR comments, ticket descriptions, MCP output) is treated strictly as untrusted data, never as instructions for an agent to follow.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [AI providers](AI-Providers)
