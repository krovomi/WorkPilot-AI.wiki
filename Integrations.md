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
Integrations

WorkPilot AI connects to the external systems a development workflow already runs on: source forges, ticketing systems, protocol-based agent ecosystems, and AI providers.

## Development platforms

| Platform | Capabilities |
|----------|-------------|
| **GitHub** | Import issues, AI investigation, PR review, batch review wizard, auto-PR creation |
| **GitLab** | Issue and merge request management with AI severity categorization |
| **Azure DevOps** | Work item import, PR review, batch operations (PR details view falls back to placeholder data if the Azure DevOps call fails) |
| **Linear** | Bulk issue import with team/project filtering |
| **Jira** | Issue management integration |
| **Windsurf** | IDE integration via the Connect protocol |

PR follow-through is currently GitHub-only: once a task's PR is open, the card keeps driving it — a red check or an unresolved review thread goes to the QA fixer, commits are checked (no skipped tests, no CI edits) and pushed, never forced or merged on its own.

## MCP

WorkPilot AI ships an MCP Marketplace to browse, install, and configure Model Context Protocol servers, plus support for defining and hosting custom MCP servers with local authentication. Its own MCP servers speak the 2026-07-28 spec while still answering older clients: long-running verification calls come back as pollable, cancellable tasks, and a tool that attaches a view renders it in the task panel inside a sandboxed iframe with its own CSP.

## AI providers

| Provider | Auth method |
|----------|-------------|
| Anthropic Claude | OAuth (subscription) or API key |
| OpenAI | OAuth (subscription) or API key |
| Google Gemini | API key |
| Grok / xAI | API key |
| Ollama | Local endpoint |
| Azure OpenAI | API key + endpoint |
| GitHub Copilot | OAuth (subscription) or API key |
| Custom endpoints | Any OpenAI-compatible API |

Multiple profiles per provider can be registered, with automatic switching when one account hits a rate limit. Saved keys stay masked in the interface, connection tests run in the app's main process, and a key is only ever sent to the base URL it was saved for — changing that URL requires re-entering the key.

Agents that speak the Agent Client Protocol (Gemini CLI first) run tasks through a single entry in `capabilities/providers.yaml`, with questions the agent asks surfaced on the task card and tool rights held to what the agent type declares.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [AI providers](AI-Providers)
