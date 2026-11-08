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

WorkPilot AI connects to the forges and trackers teams already use, so that tasks and reviews flow in both directions instead of living only on the Kanban board.

| Platform | Capabilities |
|----------|-------------|
| **GitHub** | Import issues, AI investigation, PR review, batch review wizard, auto-PR creation |
| **GitLab** | Issues and merge request management with AI severity categorization |
| **Azure DevOps** | Work item import, PR review, batch operations — the PR details view is experimental and falls back to placeholder data when the Azure DevOps call fails |
| **Linear** | Bulk issue import with team/project filtering |
| **Jira** | Reads issues, their details and attachments, and turns them into tasks |
| **Windsurf** | IDE integration via the Connect protocol |
| **JEV (TypeSafe)** | Optional classification before planning and risk/coverage hints before reviews, off by default, per workflow |

On top of these, two mechanisms extend what WorkPilot can reach:

- **MCP Marketplace** — browse, install, and configure Model Context Protocol servers from a catalog.
- **Custom MCPs** — define and host your own MCP servers with local authentication. Each server's tools are pinned by the fingerprint of what the model reads: a new tool, or a changed description, waits for explicit approval in Agent tools → MCP servers (old and new descriptions shown side by side), and a description that reads like a hidden instruction asks for extra confirmation before it is trusted.

Beyond these integrations, WorkPilot's own **Board over MCP** server (`workpilot-board`) works the other way: it exposes the project's Kanban — cards, specs, backlog, roadmap, and Ideation's ideas — to external AI tools such as Claude Code, Codex, Gemini CLI, GitHub Copilot, Cursor, Claude Desktop, Windsurf, and OpenCode. It can be added to any of these from Project settings in one click, and in server mode the same tools are reachable over HTTP with a personal access token. Starting a build, approving a plan, and merging always stay human decisions made on the card itself, never automated through this channel.

Taken together, these integrations are read- and review-oriented at the boundary (importing work, assessing risk, surfacing reviews) while anything that changes code or merges it continues to run through WorkPilot's own pipeline and human approval steps.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [AI providers](AI-Providers)
