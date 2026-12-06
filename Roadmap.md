# Roadmap

> 🌍 **English translation is auto-generated on release.** See the [French version](Roadmap.fr) for the current complete page.

Upcoming features, in-flight work, and the long-term vision.

<!-- AUTOGEN:NARRATIVE:START -->
## Roadmap

The Roadmap view is the product-planning counterpart to the Kanban build pipeline: it holds the project's vision, phases and candidate features as a Kanban of its own, so planning and shipping stay in the same app.

Each roadmap item carries a **MoSCoW priority** (Must have, Should have, Could have, Won't have), can be compared against **competitors**, and can be voted on — letting a team surface which planned features matter most before committing engineering time to them. Any roadmap feature can be checked against what already exists on the build board via **Ask the board**'s "Check an idea," so the same feature isn't planned twice, and any item becomes an actual Kanban task with a single **Build** action — handing it straight into the spec → planner → coder → QA pipeline.

Roadmap sits alongside two related planning views that feed it or are fed by it:

| View | Role |
|---|---|
| **Roadmap** | Vision, phases, MoSCoW priorities, competitors, votes; turns a feature into a task |
| **Ideation** | Agents scan the project and propose improvements by type, each with rationale and files |
| **Insights** | Ask about the codebase; a finding can become a task in one click |

Roadmap items are plain planning data — no code is written from the Roadmap view itself. Turning an item into a task via **Build** feeds it into the same governed pipeline as any other Kanban card: it is planned, coded in its own git worktree, reviewed by QA, and only reaches the project through a pull request a human reviews.

The view is reachable from the desktop app's menu and, like the rest of the Kanban board, is covered by the "Ask the board" semantic search so planned-but-unbuilt features are discoverable in natural language, in English or French, from the desktop or a team server.
<!-- AUTOGEN:NARRATIVE:END -->

## Recent releases

### v1.8.0 — current stable (December 2026)

- **Changes, live**: a task's Changes tab lists the files of its future pull request while the agent writes (added, modified, deleted, renamed, not committed yet), by subtask, by folder or as a graph, with the open file's diff refreshed by itself, « Follow the agent » and an activity rail; « Right now », the subtasks and the review card lead to it, and the change graph became one of its views. On a team server the server pushes each change to the desktop and the phone, which opens any file's diff
- **Working docs** (formerly « Files »): the request, the spec, the plan read as phases and steps with their state, the code context, the complexity, the QA reports and every other file written for any provider, readable or raw
- **Time ruler**: three time ranges per estimated task (agents alone, with AI help, without AI), each with its source and reliability, on the cards, the task, the list and the timeline; the agents' range is calibrated without any model on their real time, the human ones on Jira's logged time, the team's scale (refinable by AI) or declared time (off by default, admin-only on a server); sprint planning in points or time, « Estimated vs actual » and « Time saved » reports; on a team server and the phone too. Points stay the sprint's unit
- **« Update all »** in CLI Tools runs every agent CLI update at the same time; one failure no longer stops the others
- **« Plan de vol » visual identity**: new app icon on Windows, macOS and Linux, new iOS and Android icons (with Android 13 themed icons), the logo in the team server's emails (embedded, nothing loaded from the Internet), README and wiki banners that follow GitHub's light or dark theme, and the brand charter in `docs/brand.md`

### v1.7.0 — December 5, 2026

- **Jira end to end**: Jira Cloud, Data Center and Server (API token, scoped token or personal access token), an account saved once in Settings > Forge and Jira accounts and picked per project; the import panel lets Jira run the search (words, my tickets, current sprint, unfinished, JQL, more pages); an imported ticket keeps its points, sprint, epic, parent, labels and component, is never imported twice and can be refreshed; the PR's link, a comment and a status change go back to the ticket when the PR opens and merges; agents get the project's Jira as an MCP server, read-only unless allowed; the same on a team server with each member's token, and on the phone
- **Linked tickets**: link a task by hand to a Jira ticket, an Azure DevOps work item or a GitHub or GitLab issue, read before the link, with a comment on the ticket that names the task (removed at unlink), a badge per ticket on the card and search by key; on the desktop, a team server and the phone
- **Azure OpenAI** as a real provider: endpoint, key and deployments, one account per resource, the key only sent to its own endpoint, each member's own accounts on a team server and the phone
- **Settings > Scheduling**: every project's scheduled tasks, days and a time or a cron expression with its next runs, chains of cards that start one after the other, and a scheduler that starts with the app or by hand and checks every 5 to 120 seconds
- **« Right now »** at the top of a running task's Overview: the phase, what the agent works on, the subtasks done, a way to the logs and to « Guide the agent »
- **Captures in the pull request**: a task that changes a screen takes its screens before and after, replaces personal data with fakes of the same format, and shows them in its PR on GitHub, GitLab, Azure DevOps and Bitbucket; a Captures tab in the task, a camera on the card, review and publish from the phone
- **Resume what was interrupted**: tasks cut by closing the app or a crash, and runs cut by a team server restart, read « Interrupted » and are offered to resume where they stopped
- **Quality**: dead code removed across the codebase, test coverage raised to 99.5 % (backend) and 96 % (interface) with many fixes found on the way, and security hardening of the server, the desktop app and the mobile app

### v1.6.1 — November 28, 2026

- **Plan a sprint**: the Plan view shows a capacity gauge in points against the velocity of the last 3 sprints (or a target for a first sprint) and the team's availability in %; tasks move by drag and drop or the keyboard, the last move can be undone, the backlog has quick filters (urgent, bugs, not estimated) and « Estimate », carried-over and waiting tasks are marked, and a planned sprint starts from the view
- **Propose the sprint**: from the sprint banner, the Plan view or a new sprint, set the goal, the capacity and the intent (Balanced, Safer, Bugs first, Around the goal); rules rank the backlog and add blockers first, the selected provider's model composes the sprint with a reason per task, the best that do not fit are shown under the capacity line, variants and a suggested goal, then one undoable « Add N tasks »; rules propose alone without a model, and the model only reads titles, the start of descriptions, priority, type, points, labels and dependencies
- **The active sprint above the Kanban**: dates, days left, progress, its tasks only, plan, start or close it
- **Dates in the app's language**: 28/11/2026 and 14:30 in French, 11/28/2026 and 02:30 PM in English, calendars starting on Monday in French, on the desktop and the phone, no raw dates left
- **Fixes**: a task's Docker microVM reaches only the task's allowlist, a command stopped at its timeout stops inside the VM, sbx starts without the host's credentials; the release builds ask for a Node.js the pinned REA accepts

### v1.6.0 — November 28, 2026

- **Agile Kanban, as in Jira**: Failed and Abandoned columns with the reason, the Blocked flag, sprints with points, swimlanes, Board / List / Timeline layouts, reports (burndown, velocity, cumulative flow, cycle time, throughput), labels, quick filters, saved views and auto-archive, in local and server mode
- **Ask the board** in any language: every related ticket, roadmap item, idea and merged change, ranked by meaning with a local embeddings model first, and « Check an idea » for a planned feature; on the desktop, a team server and the phone
- **Faster board**: cards coloured by type with a preview on hover, quick add, right-click menus, Ctrl/Shift selection with bulk actions and Ctrl+Z, column bands with a capacity gauge, run facts on finished cards, a short AI check before the first start
- **Several accounts per AI provider and per forge**: a default, a spend and monthly budget per account, one pinned per project or Kanban card, failover first to the same provider's other accounts; Copilot, Codex CLI and Gemini CLI with several sign-ins; each member's own accounts on a team server
- **New providers and forges**: OpenRouter and Hugging Face as first-class providers, Bitbucket Cloud as a forge
- **Where the long suites run**: here, on the forge's CI from a branch pushed without a PR, or on the server, from the machine's free resources; touched tests first, other green cards rebased after a merge
- **Approval tiers** N0 to N3 on every pull request, an express lane for dependency PRs; **code mode** (`run_script`, Claude Code's REPL); an optional **Docker Sandboxes microVM** per task
- **Team server**: usage measured within the GDPR (my usage, export, erasure, page activity off by default), a daily report by email, monthly token budgets per person, group and project, a health page and Prometheus metrics, a forgotten password reset, any OpenID Connect provider, a configurable install for a VPS, the local network or one computer
- **Mobile app** redesigned: project tabs, a « For you » inbox, board search and quick actions, a tablet layout, team chat, ask the board, the organization's overview
- Also: execution waves, Pixel Office seasons, replay sharing and video export, device matrix, Browser Agent recorder, deploy watch and rollback, review feedback that learns, memory lifecycle, governance policy, WinDev, REA and many fixes

### v1.5.0 — November 10, 2026

- **Guardrails as code**: a versioned, layered policy that agents cannot get around, enforced in task worktrees too; every tool result is scanned for prompt injection before the agent reads it
- **Red team**: after QA, an agent tries to break what the task built, judged by WorkPilot's own run
- **Plan rehearsal** replays a spec's plan over the base branch before the build; the **migration guard** reviews a task's migrations for data loss, renames, NOT NULL without default and locks, on every stack
- **Quality agents for every stack**: accessibility (WCAG 2.2 score per criterion and page, dynamic scan), i18n (key proposals, plurals, RTL), API contract watcher (against the target branch, consumers, QA gate), doc drift, flaky tests (cause and fix card), compliance evidence, onboarding story per role; fixes go on a review branch
- **Release Train** deploys the services of an approved train file in dependency order, with health and smoke checks, a click per production service and cascading rollback
- **Git history surgeon**: squash, reword and split a branch's commits onto a new branch with the same code, never pushed
- **Best-of-N arbiter** when variants do not do the same thing; **carbon budget** per month with an ESG export; **production incidents** (Sentry or an inbox) become bug-fix cards
- **Notebooks**: cell dependencies, runs in a fresh kernel without credentials, long cells turned into functions on a review card
- **Personal coach**: your coding style per language, learned from your git history and lint config, given to the coder and QA fixer; editable and exportable
- **Fixes**: the release builds on the tag again, « Install SOUL.md » in the packaged app; **security**: deepmerge patched in the mobile app

### v1.4.1 — November 9, 2026

- **Every write goes through review**: the test generation studio, Import Design, the changelog, pair programming and the Kanban quick command write on the branch of a « Generated code » card in Human Review; you read the diff, then « Create PR »
- **A lighter left menu**: a rail of spaces with one panel at a time, « My menu » for pinned and recent pages, the Toolbox in four hubs (20 entries become 9), the 14 beta pages in a **Labo**, an offer to hide pages unused for 30 days; Ctrl+K and `/` find all 77 pages by name, group or keyword
- **Kanban**: an « Open PR » column while a pull request waits, a « Generated by a page » filter, **Purge** of the worktrees of finished cards (a merged PR also removes its worktree and local branch)
- **Diffs in git colours** in every theme, syntax highlighting for every stack, changed words marked, an Auto side-by-side layout and a diffstat per file
- **First run**: the wizard sets up any AI provider (Codex, Copilot, Gemini, OpenCode, Ollama, Mistral…) and its last screen says honestly which ones are connected
- **Multi-repo** changes run on the provider, model and effort you pick; **CI/CD Triggers** start the pipeline (GitHub Actions, GitLab CI, Azure Pipelines, Jenkins) when an agent opens a task's PR or the PR is merged
- **Learning loop**: builds analysed by a model of whichever provider is selected, and the lessons now reach the spec writer and its critic too
- **The UI charter follows the active colour theme**, Import Design, the test studio and the Visual to Code canvas included
- **Fixes**: test generation studio runtime, the quick command with a Claude subscription and every provider, Mistral/DeepSeek/Grok outside the packaged app, deleting a server project stops its agents first, the Slack/Teams webhook URL stored encrypted, « Copy path » under WSL
- **Security**: dependency alerts fixed (oauthlib 4.0.1, glob, minimatch, fast-uri in the bundled archify renderer)

### v1.4.0 — November 8, 2026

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
