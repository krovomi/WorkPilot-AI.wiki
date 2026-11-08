# Roadmap

> 🌍 **English translation is auto-generated on release.** See the [French version](Roadmap.fr) for the current complete page.

Upcoming features, in-flight work, and the long-term vision.

<!-- AUTOGEN:NARRATIVE:START -->
## Roadmap

WorkPilot AI ships a dedicated **Roadmap** module for AI-assisted feature planning, laid out as a Kanban of features rather than a flat list. Each feature card carries a product vision statement, target audience, phased rollout, and a MoSCoW priority (Must/Should/Could/Won't).

| Capability | Detail |
|---|---|
| Prioritization | MoSCoW classification per feature |
| Phasing | Features organized into rollout phases |
| Competitive input | Competitor analysis informs planning |
| Voting | Votes imported from Canny or GitHub feed into prioritization |
| Execution | A **Build** button turns any roadmap feature directly into a task |

The Roadmap is also exposed outside the desktop app through two integration paths:

- **Board over MCP** — the `workpilot-board` MCP server lets AI coding tools (Claude Code, Codex, Gemini CLI, Copilot, Cursor, Windsurf, OpenCode, etc.) read the roadmap as an MCP resource alongside the Kanban board and Ideation's ideas, so an agent working from an editor can consult product priorities without leaving its session. In server mode, the same tools are reachable over HTTP with a personal access token.
- **Mobile App** — in server mode, the iOS/Android client follows the shared roadmap alongside the dashboard, Insights, and ideas, so a team member can review planned features from their phone.

In **Multi-User Server Mode**, the roadmap is a shared, live feature for the whole team: it is served per `project_id`, kept isolated between organizations, and updates in real time for every member rather than living only on one person's machine.

The Roadmap sits alongside **Ideation** (which scans the codebase for improvement ideas by type — security, performance, code quality, UI/UX, documentation) as one of WorkPilot's two feature-discovery surfaces, both of which funnel directly into the same Kanban build pipeline (planner → coder → QA reviewer → QA fixer).
<!-- AUTOGEN:NARRATIVE:END -->

## Recent releases

### v1.4.0 — current stable (November 8, 2026)

- **One UI charter**: every module (Workspace, Agents, Development, Explore, Git, Planning, Toolbox) and every Settings page in the Visual to Code style: kicker header, pill tabs with counters, cards with a coloured rail, one primary button in a bottom command bar; Settings translated and grouped by coloured theme
- **Automatic split into small PRs**: after planning, a task over the review ceiling of its kind (100 lines for a hotfix, 200 for a bug fix or an upgrade, 300 for a refactoring, 400 for a feature, tests or docs) becomes "Part k/N" cards, one PR each; independent parts run in parallel, dependent ones stack; a merged part moves the next one on (GitHub, GitLab, Azure DevOps); one colour, mark and `groupe/<id>` label per group, on the board, the phone and the forge
- **Visual to Code** checks the whole architecture: expected or refused links with their reason, a relation list per pair of stacks, incompatible technologies, a "Points to watch" panel
- **Import Design** rebuilt: 15 stacks detected, six live steps, reviewed files written into the project in one click
- **Test generation studio**: coverage gaps, unit, E2E and TDD in 14 languages, framework read from the file's own stack
- **Docs and drift** rebuilt: coverage per language, doc comments in each language's convention, drift by severity
- **Every stack**: code review and refactoring smells, regression tests, i18n catalogues, release train, environment snapshots and pipeline generator for .NET, Java, Kotlin, Go, Rust, PHP, Ruby, Dart/Flutter, Swift, Elixir and more
- **Mobile platforms box** that names the project's framework, or offers setup tasks on a project without an app
- **CLI Tools**: one-click update for OpenCode, Antigravity, pi, Gemini CLI and Hermes too
- **Fixes**: Python environment rebuilt when its interpreter is gone, analyses no longer blocked before the first task, honest Dependency Sentinel and Code Migration

### v1.3.4 — November 7, 2026

- **Team server, every feature shared**: board, roadmap, ideation, insights, context, changelog, analyses, GitHub and GitLab views, AI reviews and automations, live for everyone; organisations isolated, roles, groups and admins; each run sees only its own project
- **Mobile app** (iOS, Android) for the team server: board, cards, runs, plan approval from a notification, dashboard, insights, roadmap, GitHub and GitLab, admin
- **Steering**: guide the agent while it works, from the task, the phone or the CLI
- **Point and change**: click an element of the task preview and say what to change
- **Guided review**: the diff in the order of the plan, subtask by subtask, with line comments sent to the fixer
- **Stacked tasks** on a prerequisite's branch, linked with `gh stack`
- **Hard gates after QA**: invented packages (`deps-exist`), tests that do not bite (`tests-bite`), formal proofs (`proof-checks`)
- **Worktree recipe** per stack, and your own in `.workpilot/worktree.toml`
- **Agent Trace**: which lines of the PR the AI wrote, and a provenance dossier per PR (SBOM of added packages, gates, verdict)
- **Requirement traceability**: each requirement linked to its files and tests, kept after the merge
- **Proof video**, walkthrough GIF in the PR, and a comparison with the base branch
- **MCP tool pinning** against hidden instructions and tool swaps
- **Board over MCP** for Claude Code, Codex, Gemini CLI, Copilot, Cursor, Claude Desktop, Windsurf, OpenCode and Hermes
- **Cross review** by a second engine, review lessons as project rules, engine recommended per kind of card, candidate rules measured on the bench
- **.NET upgrades** 8 → 9 → 10 → 11, one release at a time; Hermes 0.23
- **Visual to Code** as a node graph, with your own bricks and interaction texts
- **Voice assistant** from anywhere (Ctrl+Shift+Space), transcribed locally
- Default profiles on Claude 5.5; release SBOM and provenance attestation

### v1.3.2 and v1.3.3 — October 28-29, 2026

The app starts again (1.3.2), the Claude reconnection holds on Linux and WSL (1.3.3), and the wiki follows each release.

### v1.3.1 — October 28, 2026

- **PR follow-through**: the card keeps driving its PR to merge (red checks and review threads go to the QA fixer; the merge stays human)
- **Goal mode**: a command and its exit code decide when a task is done
- **Needs you**: desktop, ntfy or Telegram notice when a task waits; approve a plan from Telegram
- **OpenTelemetry GenAI traces** for every provider
- **Best-of-N**: one task built 2 to 4 ways, ranked on numbers, you keep one
- **Automations**: a labelled issue, a red CI or a schedule creates a draft card
- **ACP agents**, Gemini CLI first
- **OS sandbox** (bubblewrap, Seatbelt) around agent commands
- **MCP 2026-07-28**: tasks and MCP Apps in the task panel
- **Repo bench**: finished cards replayed by every engine, judged by hidden tests
- **Windows apps** (WPF, WinForms, WinUI) verified through UI Automation
- **Honest effort**: each provider gets the effort on its own scale, and the picker shows what is sent
- Hardening lots M1 to M10 (no command built from the UI, no stored secret in the renderer, checked IPC boundary, CI that builds what ships, dead code removed)
- ⚠️ **Breaking**: the Continuous AI daemon is removed; automations replace it

### v1.3.0 — October 20, 2026

pi (pi.dev) as harness and provider; invisible provenance characters stripped from every file an agent writes; CI names the failing test.

Full notes: [CHANGELOG](https://github.com/krovomi/WorkPilot-AI/blob/main/CHANGELOG.md).

---

➡️ Continue: [FAQ](FAQ)
