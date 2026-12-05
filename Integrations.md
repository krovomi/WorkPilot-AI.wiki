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
Integrations

WorkPilot AI connects to the tools teams already use for planning, code hosting, and communication, letting agents work with existing tickets and pipelines rather than a closed system.

**Issue trackers and forges**

- **Jira** (Cloud, Data Center, and Server) is the deepest integration: accounts are saved once and picked per project, authenticated with an API token, scoped token, or personal access token. The import panel uses Jira's own search (keywords, "My tickets," current sprint, JQL) and imported tickets keep their points, sprint, epic, parent, labels, and component. "Refresh from Jira" re-syncs a ticket, and opening or merging a task's pull request writes the PR link, an optional comment, and a status change back to Jira. Agents given Jira access get it as a read-only (or, if configured, writable) MCP server.
- **Linked tickets** let any task be connected by hand to a Jira ticket, an Azure DevOps work item, or a GitHub/GitLab issue — read before linking, with a comment naming the task that is removed on unlink.
- **GitHub, GitLab, Azure DevOps, Bitbucket Cloud, and Linear** support importing issues, investigating them, and reviewing pull requests, with multiple accounts per forge and GitHub triage comparing issues by meaning.

**Review and automation**

AI PR review learns from feedback: rejected finding categories are downgraded and eventually stop being raised, except for security and critical issues. Automations turn events — a labelled issue, a red CI build, a schedule, or a production incident — into draft or chained cards. CI/CD triggers can kick off pipelines on PR open/merge, watch the resulting deployment, and offer a rollback or incident report.

**Extensibility and notifications**

| Area | Support |
|---|---|
| MCP | Marketplace with security-scored servers, custom MCP servers, sandboxed low-score servers |
| Notifications | Slack, Teams, Discord, Google Chat, webhooks, ntfy, Telegram |

These integrations are available identically from the desktop app, a team server, and the mobile app.
<!-- AUTOGEN:NARRATIVE:END -->

## Bitbucket Cloud and several forge accounts

**Bitbucket Cloud** is a forge like the others for a local project: issues and pull request views, Bitbucket Pipelines in the CI loop, and the task's PR opened by the backend. Its token is encrypted in `.workpilot/.env`, masked to the interface, and only ever sent to api.bitbucket.org. Design: [bitbucket.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/bitbucket.md).

**Several accounts per forge**: GitHub, GitLab, Azure DevOps and Bitbucket accounts are registered once for the app, tokens encrypted in the main process, and each project names its own in its `.workpilot/.env`. Each project reads its issues, PRs and pipelines from the repository of its own git remotes; an empty repository, or one that is none of the remotes, is flagged with the right one a click away. Design: [forge-accounts.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/forge-accounts.md), [forge-repositories.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/forge-repositories.md).

## Jira end to end and linked tickets

**Jira Cloud, Data Center and Server.** A Jira account is saved once in Settings > Forge and Jira accounts (an API token with its Atlassian email, a scoped API token, which goes through Atlassian's gateway, or a Data Center personal access token) and each project picks its own, as for the forges; the token stays encrypted on the computer and only serves Jira calls.

**Import.** The Jira panel beside the board lets Jira run the search: your words, type and status, « My tickets », « Current sprint », « Unfinished », your own JQL and « Load more ». An imported ticket keeps its story points (used by sprints when the card has no estimate), its sprint (the card joins the board's sprint of that name, created as planned if missing), its epic and parent, its labels and first component; images attached to it come along. A ticket already on the board reads « Imported » and is never imported twice, and « Refresh from Jira » reads a card's ticket again without moving the card.

![Jira import panel](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/jira-import.png)

**Write-back.** When the PR of a card imported from Jira opens, the ticket gets the PR's link, a comment (can be turned off) and the status you chose, read from the project's Jira workflows; at the merge, the merge status. Agents given « jira » get an MCP server built from the project's Jira settings (Atlassian's own server for Cloud, mcp-atlassian for Data Center), read-only unless the settings allow agents to change Jira.

**Linked tickets.** Any Kanban task can be linked by hand to a Jira ticket, an Azure DevOps work item or a GitHub or GitLab issue: « Link a ticket » in the task's detail or the card's menu takes a key, a number or an address, reads the ticket before the link, and can write a comment on it that names the task (removed when you unlink). The card shows a badge per ticket and the board's search finds it by key.

![Link a ticket](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/tracker-link.png)

**Team server and phone.** A server project describes its Jira once (Cloud site or Data Center host allowed by `WORKPILOT_JIRA_HOSTS`, project key); each member searches, imports, links and writes back with their own token, and the server's runs follow the PR to Jira. The mobile app searches Jira, imports up to 20 tickets at a time and shows and edits a task's linked tickets. Design: [jira-integration.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/jira-integration.md), [tracker-links.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/tracker-links.md).

---

➡️ Continue: [AI providers](AI-Providers)
