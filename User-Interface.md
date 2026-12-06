# User interface

Guided tour of the WorkPilot AI desktop application.

---

## 🗂 Main views

The sidebar gives access to all features. Here are the most important ones for a new user:

| View | Purpose |
|------|---------|
| **Kanban Board** | Visual task management, from spec to merge |
| **Agent Terminals** | Parallel AI terminals for pair work |
| **Mission Control** | NASA-style multi-agent supervision |
| **Insights** | AI chat to explore your codebase |
| **Ideation** | Discover bugs, optimizations, vulnerabilities |
| **Roadmap** | AI-assisted feature planning |
| **Architecture Visualizer** | Dependency and module graphs |
| **Changelog** | Auto-generated release notes |
| **Analytics** | Cost, consumption, execution time |
| **Code migration** | Framework, version and language migrations, planned here and applied by a Kanban task |
| **Settings** | AI providers, integrations, preferences |

Since 1.3.4, views that overlap are grouped into **tabbed hubs** (agent history, costs and
estimation, MCP tools, project context, Git impact and history, docs and drift, debt and
refactoring, arena): no view is removed, and a view opened from the command palette or a
notification opens in its hub, on its tab. On a team server, the iOS and Android app follows the
same Kanban from your phone.

The menu is yours: drag a page onto another space of the rail, reorder the pins of « My menu », or use **Customize the menu** (up, down, move to a space, move the space) with the mouse or the keyboard; **Restore the original order** keeps your pins and hidden pages. Drag the right edge of the menu to widen or narrow it (240 to 480 px, double-click resets it, Tab then the arrows from the keyboard). On a team server, the menu you arranged follows you on every computer.

![Customize the menu](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/menu-customize.png)

Since 1.4.0, every module and every Settings page share **one UI charter**, taken from Visual to Code: a header with its group as kicker, pill tabs with counters, cards with a coloured rail, a command bar at the bottom with a single primary button, in every theme and both languages.

---

## 📋 Kanban Board

![Kanban](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/kanban.png)

### Typical columns

| Column | Role |
|--------|------|
| **Planning** | Tasks created, spec and plan being written or awaiting approval |
| **Queue** | Ready to start, waiting for a free agent slot |
| **In Progress** | Multi-agent pipeline running |
| **AI Review** | QA and the independent review pass |
| **Human Review** | Results ready for your review |
| **Done** | Merged or PR created |
| **Failed** | Tasks that ended in error or with a failed review, with the reason |
| **Abandoned** | Tasks set aside, with why (duplicate, won't do, PR closed without merge…); resume one to work on it again |
| **Red Build** | Shown when the project's CI has run on a task branch: a red run moves the card here and starts an automatic repair, up to three times |

The toolbar holds on one line from 1,280 px wide: refresh, search, filters, saved views and the quick command. Its « ⋯ » menu holds **Multi-repo** (one change across several repositories, one card per repository) and **Purge** (frees the disk space held by the worktrees of finished cards), each with a sentence saying what it does. While a task runs, the red **Stop all agents** button at the foot of the rail (Ctrl+Shift+.) pauses every running task.

### Split tasks

A task too big for one small PR splits itself after planning into « Part k/N » cards (see [Advanced features](Advanced-Features)). The parts of one task share a colour and a written mark; a click on the mark shows only that group, and the toolbar chip shows everything again.

![Task detail](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/task-detail.png)

### Agile board (as in Jira)

- **Blocked**: flag a task with what blocks it; it stays in its column with a red banner, and its own lane when lanes are on.
- **Sprints** (toolbar « Sprints »): plan, start, close (unfinished tasks carried over). Points come from Smart Estimation and stay the sprint's unit; durations appear only as sourced ranges (see Time ruler). ([sprints](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/kanban-sprints.md))
- **Swimlanes**: cut the board by sprint, sub-project, priority, type, source or parent; dragging a task to another lane changes that field. ([swimlanes](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/kanban-swimlanes.md))
- **Board, List, Timeline**: the toggle next to « Sprints ». The list sorts by any column; the timeline draws each task from its start to its end (or today), with the sprints along the top. Saved views keep the layout. ([list](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/kanban-list-view.md), [timeline](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/kanban-timeline.md))
- **Reports**: burndown, velocity, cumulative flow, cycle time, throughput and unsuccessful ends, measured from the status history. ([reports](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/kanban-reports.md))
- **Labels and quick filters**: « Labels… » in a task's menu; Blocked, Changed this week and, on a team server, My tasks. Settings → Display can archive finished tasks after 7, 14 or 30 days. ([labels](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/kanban-labels.md), [auto-archive](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/kanban-auto-archive.md))

![Swimlanes by sprint](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/kanban-lanes.png)

![List view](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/kanban-list.png)

![Timeline](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/kanban-timeline.png)

![Reports](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/kanban-reports.png)

### Planning a sprint

« Plan » on a sprint opens the backlog and the sprint side by side.

- **Capacity gauge**: the sprint's points against the velocity of the last 3 closed sprints, with their bars beside it. A team that is short this sprint sets its availability in %. A first sprint, with no history yet, aims at 20 points. The « Points / Time » switch shows the sprint in time instead: the three ranges summed (probabilistically, not bound by bound), the time saved, and how often past ranges held.
- **Moving tasks**: drag them from one side to the other (ticked tasks go together), or press → / ← on a title; « Undo » or Ctrl+Z takes the last move back. The backlog has quick filters (urgent, bugs, not estimated), and « Estimate » runs Smart Estimation on a task without points.
- **On the sprint side**, a task carried over from the previous sprint says so, and a task waiting on one left in the backlog shows « Waits on… » with « Add it too ». A planned sprint starts from the view.
- **Propose the sprint** (on the sprint banner and in the planning view): the rules rank the backlog (priority, bugs, what a task unblocks, the sprint goal, age), then the selected provider's model composes the sprint up to its capacity and gives a reason for each task, in the app's language. A task's blockers come in first, and the best tasks that don't fit are shown below the line. Four variants: Balanced, More careful (80 % of the capacity), Bugs first, Around the goal. When the sprint has no goal, one is suggested. Nothing moves until « Add N cards », which can be undone. Without a model, the rules propose on their own.
- **Privacy**: the model only reads a task's title, the start of its description, its priority, type, points, labels and dependencies, never who works on it.

Design: [kanban-sprints.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/kanban-sprints.md), [sprint-proposal.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/sprint-proposal.md).

![Propose the sprint: the cards offered in dashed violet with their reason, the capacity line and what falls below it](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/sprint-proposal.png)

### Time ruler

Each estimated task shows three time ranges on one small ruler (log scale, 5 min to 3 weeks): **agents alone** (violet), a person **with AI help** (teal) and a person **without AI** (orange). Hover a card for each range's source and reliability; the task detail's « Estimated time » card adds the PR review, then, once the task is done, the agents' real time and the time saved.

- **Agents**: calibrated without any model on the agents' working time (in progress and AI review) of the project's finished tasks, by points and type; starting values until 5 tasks are done.
- **People**: the time logged on imported Jira issues, else the team's points-to-hours scale (Settings › Project › « Time estimates », which « Refine with AI » can adjust with any provider), else starting values. With AI help: times the team declares, else the scale times an AI-help factor (0.5 to 1 by default).
- **Declaring time** is optional and off by default: a bracket (« 1–2 h ») kept on the task without anyone's name, read only in aggregate. On a team server an admin turns it on, members are told, and turning it off erases every declaration.
- **Reports**: « Estimated vs actual » (did the agents' ranges hold, aimed at about 60 %) and « Time saved ».
- **Privacy**: only the agents' machine time is measured; nothing is counted per person.
- **Server and phone**: the desktop computes the same figures from the server's board; the phone app shows the ruler under each card and an « Estimated time » section on the card.

Design: [task-time-ranges.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/task-time-ranges.md).

![Estimated and real time of a finished task](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/time-ruler.png)

### Working fast on the board

- **Card colours**: each card takes the colour of its type (14 types in 5 families: feature, bug fix, refactoring, security…), read from its kind, category, severity and origin, nothing to fill in; a preview opens after 700 ms on hover. A finished card shows the agents' time, tokens and cost, who created it and who started it.
- **Quick add** from Planning, Queue and In Progress: one card per pasted line; « + » in In Progress creates the card and starts it.
- **Right-click** on a card or a column: the same actions as « ⋮ » (Type ▸, Priority ▸, Edit…). **Ctrl/Shift** click and Ctrl+A select several cards for bulk actions, and a whole selection drags at once; a delete waits a few seconds and Ctrl+Z takes it back; F2 renames in place, the arrow keys move between cards and Ctrl+/ shows the keys.
- **Column bands**: each header is tinted with the column's colour, with a big count, a capacity gauge (In Progress slots, WIP limit) that turns amber, and a one-line summary you can hide.
- **Before the first start**, the machine is checked (git, a first commit, the account) and a short card is read once by the AI, which may ask up to three questions; it never blocks the start.

Design: [kanban-quick-edit.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/kanban-quick-edit.md), [kanban-card-colors.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/kanban-card-colors.md), [kanban-columns.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/kanban-columns.md), [task-readiness.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/task-readiness.md).

### Ask the board

Ask a question in any language (« has the CSV export already been done? ») and get every related ticket, with the roadmap, the ideas and the merged changes. The selected provider's model translates the question into the board's languages, words (BM25) and meaning (an embeddings model, local first) rank the candidates, and the model judges what the answer covers; without a model the ranking answers alone. « Check an idea » tells a product owner whether a planned feature is already there. It works on a local board, on a team server's board from the desktop, and in the mobile app. Design: [board-ask.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/board-ask.md).

### Where the long suites run

Before a full QA review, the app decides without a model where the project's full suite runs: on this machine, on the forge's CI from the task's branch pushed without a PR (GitHub Actions, Azure Pipelines, GitLab CI, Bitbucket Pipelines, Jenkins), or on the WorkPilot server, from the free CPU, RAM, GPU and VRAM and the suite's measured load; with no room, the suite queues, it is never skipped. The touched tests run first, a card's own choice wins over the project's, the merge waits while the CI runs, and after a merge the other green cards take the new base and run again. Design: [test-placement.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/test-placement.md), [suite-base-refresh.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/suite-base-refresh.md).

### Resuming after a close or a crash

Closing WorkPilot pauses the builds that run (the Pause button's own pause, in every spec copy), and the next launch asks which to resume. Each build shows its project, its provider and model, how it stopped (WorkPilot closed, WorkPilot stopped without closing, or « Stop all agents ») and where it picks up: Spec, Plan, Code n/m with the next subtask, or QA.

- **Ticked by default**: what the app interrupted. A « Stop all agents » or voice « stop » is listed unticked, and a build whose resume would fail at once (Claude sign-in expired for a build on Claude, spec folder gone) is unticked with the reason and a « Reconnect » link.
- **In Progress limit**: each project's limit is kept; past it, a build waits and starts when a slot frees up.
- **Later** (or Escape): the builds stay paused and are not offered at the next launch. Their card reads **Interrupted**, with how and when in its tooltip, and a Resume button; a paused card is never read as « Stuck », so the stuck recovery never resets the subtask it stopped on. The toolbar's « N interrupted tasks · Resume… » brings the list back.
- **Settings > Agent Settings**: Ask me (default), Resume all (what the app interrupted, without your own stops) or Resume none. « Next time » in the dialog saves the same choice.

Every resume takes the Resume button's path: the backend re-enters the phase from the spec folder, continues the subtask the build was on and reopens the Claude session when there is one, on every provider. Design: [pause-resume.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/pause-resume.md).

**With a team server.** A run that was going when the team server restarted reads **Interrupted**, not failed, and the same prompt lists it: in the desktop app at launch or at sign-in, and in the mobile app once signed in. Your own runs are ticked; a project owner also sees the team's, unticked, with who started them. Resume starts the same phase with the same model and the same rights as Start (a build that started approved keeps its approval); Later sets them aside on the server, so no other device offers them again.

![At launch: the interrupted tasks, each with its engine, how it stopped and the step it resumes at](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/interrupted-tasks.png)

### Actions available on a card

- **Preview** (screen icon) — launches the app in the embedded **App Emulator**
- **Open Terminal** — opens the associated agent terminal
- **View Diff** — see file-by-file changes
- **Merge / Create PR / Discard** — final actions
- **Regenerate** — re-run a given phase

> 💡 Columns are **customizable**: `kanban-settings-store.ts` lets you add/remove columns and automate transitions.

---

## 🧑‍💻 Agent Terminals

![Agent Terminals](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/terminals.png)

Up to **12 parallel AI terminals**, each running its own agent session (Claude Code, Codex, Copilot…) in a task's worktree.

- **One-click task context injection**: button to automatically inject task context (spec, relevant files)
- **xterm.js 6 with WebGL** for native terminal experience
- **Claude profile per terminal**: use multiple accounts across terminals
- **Full session history**

Each terminal is driven by a **PTY daemon** (`pty-daemon.ts`) that manages process lifecycle and forwards events to the UI via IPC.

---

## 🛰 Mission Control

Dashboard to supervise **multiple agents simultaneously**.

What you see:
- 📊 **Agent grid** — each cell = one active agent
- 📈 **Live metrics**: tokens consumed, duration, progress
- 🧠 **Chain-of-thought** — agent reasoning stream
- 📁 **Modified files** per agent in real time
- 💰 **Cumulative budget** and cost alerts
- 🎚 **Controls** — pause, resume, reprioritize, cancel

Ideal for **multi-task** and **multi-repo** scenarios.

---

## 💬 Insights

AI chat dedicated to **exploring your code**.

- Semantic search powered by grepai / vector embeddings
- Cited responses with clickable file links
- Persistent conversation history
- Filters by folder / language / date

![Insights](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/insights.png)

Example questions:
- "Where is authentication handled?"
- "Which endpoints use the Redis service?"
- "What changed in the last 30 days in the payment module?"

---

## 💡 Ideation

**Proactive discovery** of potential improvements in your code:

| Category | What's analyzed |
|----------|-----------------|
| **Performance** | Inefficient loops, N+1 queries, missing cache, bundle size |
| **Security** | OWASP Top 10, vulnerable dependencies, exposed secrets |
| **Quality** | Duplication, cyclomatic complexity, test coverage |
| **Documentation** | Undocumented functions, stale READMEs |
| **UI/UX** | Accessibility, responsive, contrast |

Each suggestion can be **converted to a task** in one click.

![Ideation](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/ideation.png)

---

## 🗺 Roadmap

![Roadmap](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/roadmap.png)

AI-assisted feature planning:
- Product and competitor analysis
- Proposals for new prioritized features
- Phased breakdown
- Export as GitHub Milestones / Linear / Jira

---

## 🧩 Visual to Code

Draw the architecture as a node graph, then generate the project. Each block carries its stack, each connection a relation picked from a list fitted to the two blocks (gRPC, SignalR, MassTransit, EF Core, AMQP…) and a sentence that explains it; a refused pair says why and which block to put between them, and the status bar says whether the whole diagram is coherent. The **Design Import** tab turns a screenshot or a Figma export into components of the project's stack, in six visible steps.

![Visual to Code](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/visual-to-code.png)

![Design Import](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/import-design.png)

---

## 🧪 Test Generation Studio

Pick a file and a mode (coverage gaps, unit, E2E, TDD): the four steps of the run light up in the middle and the tests are written live on the right, in the framework of the file's own stack.

![Test generation studio](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/test-generation.png)

---

## 🔁 Code migration

In the Toolbox, **Code migration** analyses a framework, version or language migration on any stack (.NET, Java, Kotlin, Angular, Vue, React, TypeScript, Python, Go, Rust…). Pick an example or write your own sentence: the page shows the stack it detected, the target (the last stack named: « from React to Vue » targets Vue), whether the planner knows the migration, its risk and its phases and steps. **Create the Kanban task** hands that plan to a task, which migrates in an isolated worktree with the usual spec, plan, code and QA; the page itself never changes the project.

![Code migration](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/code-migration.png)

---

## 🏗 Architecture Visualizer

**Interactively** generates:
- Module dependency graphs
- React/Vue component hierarchies
- Backend service relationships
- Call-flow diagrams

Format: **zoomable SVG**, filters by package/folder, export as image or Mermaid.

---

## 📜 Changelog

Auto-generates **release notes** from completed tasks over a given period.
- Categorization: Features / Fixes / Docs / Perf
- Git tag → version integration
- Markdown export ready for GitHub Releases

---

## 📊 Analytics

**Consumption and cost** dashboard:
- Tokens consumed per agent, project, period
- Estimated cost per provider
- Task success rate
- Average time by complexity (SIMPLE / STANDARD / COMPLEX)

---

## 🎨 Customization & shortcuts

- **Command palette** (`Cmd/Ctrl+K`) — keyboard access to all features, with fuzzy search
- **7 themes**: Default, Dusk, Lime, Ocean, Retro, Neo, Forest — each with light/dark variants
- **Custom theme editor**: color picker, live preview, JSON import/export
- **Bilingual**: French ↔ English toggle in settings

👉 More details: [Customization](Customization)

---

## ⚙️ Settings

![Settings](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/settings.png)

Settings are grouped by theme (project, integrations and connections, interface and appearance, system and maintenance…), each group with its colour; every page opens on its group, title and description.

| Section | Contents |
|---------|----------|
| **AI accounts** | Every provider as a card (how it signs in, whether it answers, usage, age of its key), default provider, automatic failover chain |
| **Agent Tools → MCP Servers** | Enable/disable MCPs (Chrome DevTools, grepai, custom) |
| **Integrations** | GitHub, GitLab, Azure DevOps, Linear, Jira, Teams |
| **Kanban** | Custom columns, automations |
| **Memory** | Graphiti activation, embedder provider |
| **Appearance** | Theme, language, font |
| **Security & performance** | Agent guardrails, anomaly detection (trust score), sandbox: snapshots and rollback, restricted write mode, limits per session |
| **Diagnostics** | Connection tests, dependency versions |

---

### AI accounts

The page sums up how many providers are connected, which one is the default, whether automatic failover is on and what needs attention, then lists every provider with search and filters (connected, to connect, needs attention). The **Auto failover** tab orders the chain a task follows when it hits a limit or loses its connection. See [AI providers](AI-Providers).

![AI accounts](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/ai-accounts.png)

### Sandbox

Before each agent session the task's worktree is saved as a hidden git commit; a session stopped by the anomaly watch is rolled back to it. Restricted mode lets the agent write only the paths you list, and limits per session cap the files written, their size and more. See [Security](Security).

![Sandbox](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/sandbox.png)

### Right now

While a task runs, its Overview opens on « Right now »: the phase and since when, what the agent is working on, the subtasks done, and a way to its logs or to « Guide the agent ». Its linked tickets sit below.

![Right now](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/task-now.png)

### Changes and working docs

A task's **Changes** tab shows the files that will make up its pull request, updated live while the agent writes (added, modified, deleted, renamed, not committed yet), whatever the project's language or the AI provider. Group them by subtask, by folder or as a graph; the open file's diff refreshes by itself, « Follow the agent » opens the file it is writing, and an activity rail says what just changed. Before the first file the tab points to the working docs; once the branch is merged it shows the files the subtasks recorded. « Right now », a click on a subtask and the review card each lead to Changes, filtered on that subtask when it applies. On a team server, the server pushes each change to the desktop and to the phone, whose card marks the file that just changed and opens any file's diff. Design: [task-changes-live.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/task-changes-live.md).

![Changes](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/task-changes.png)

**Working docs** (formerly « Files ») lists everything the agent prepared for the task, in three groups (what the task must do, how the agent goes about it, reports and other files): the request, the specification, the plan read as phases and steps with their state, the code context, the complexity, the QA reports and every other file of the spec folder written for Claude or another provider. Each reads formatted or raw; a file that is not text or is too big is named without a preview.

![Working docs](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/working-docs.png)

### Scheduling

Settings > Scheduling lists the scheduled tasks of every project: days and a time, or a five-field cron expression with its next three runs; each can be edited, paused or deleted there. A scheduled task can create a **chain of cards** (Lint, then Test, then Build…) where each card waits for the previous one, and the page shows the chain's progress. The scheduler can start with the app or by hand and checks the clock every 5 to 120 seconds (30 by default); a team project's schedules are run by the server. Design: [automations.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/automations.md).

![Scheduling](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/scheduler.png)


---

## Next step

➡️ [Create a spec — from request to validated specification](Creating-a-Spec)
