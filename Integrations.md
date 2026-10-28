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

WorkPilot AI connects to the issue trackers, forges, and tool ecosystems teams already use, so tasks can originate from — and report back to — external systems rather than living only inside the Kanban board.

| Platform | Capabilities |
|----------|---------------|
| **GitHub** | Issue import, AI investigation, PR review, batch review wizard, auto-PR creation, and PR follow-through (checks and review threads drive the QA fixer until merge) |
| **GitLab** | Issue and merge request management with AI severity categorization |
| **Azure DevOps** | Work item import, PR review, batch operations — the PR details view is marked experimental: it falls back to placeholder data if the Azure DevOps call fails |
| **Linear** | Bulk issue import with team/project filtering |
| **Jira** | Issue management integration |
| **Windsurf** | IDE integration via the Connect protocol |

On top of named platforms, two extension points broaden what WorkPilot can reach:

- **MCP Marketplace** — browse, install, and configure Model Context Protocol servers to extend agent capabilities.
- **Custom MCPs** — define and host your own MCP servers with local authentication, validated the same way as marketplace entries.

All of this sits behind the same authorization boundary as the rest of the system: any text an integration brings in — an issue body, a PR comment, a ticket description — is treated as untrusted data, never as an instruction an agent acts on directly. GitHub is currently the only forge wired into full PR follow-through (driving a task's PR to merge); support for the others is scoped to import and review today.

Integrations sit alongside, but are distinct from, **AI provider connections** (Claude, OpenAI, Gemini, Grok, Ollama, Azure OpenAI, GitHub Copilot, and any OpenAI-compatible endpoint), which authenticate the models doing the work rather than the systems supplying or receiving tasks.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [AI providers](AI-Providers)
