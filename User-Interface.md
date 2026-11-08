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
| **Settings** | AI providers, integrations, preferences |

Since 1.3.4, views that overlap are grouped into **tabbed hubs** (agent history, costs and
estimation, MCP tools, project context, Git impact and history, docs and drift, debt and
refactoring, arena): no view is removed, and a view opened from the command palette or a
notification opens in its hub, on its tab. On a team server, the iOS and Android app follows the
same Kanban from your phone.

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
| **Red Build** | Shown when the project's CI has run on a task branch: a red run moves the card here and starts an automatic repair, up to three times |

### Split tasks

A task too big for one small PR splits itself after planning into « Part k/N » cards (see [Advanced features](Advanced-Features)). The parts of one task share a colour and a written mark; a click on the mark shows only that group, and the toolbar chip shows everything again.

![Task detail](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/task-detail.png)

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
| **AI Providers** | Add/remove profiles, default model, per phase |
| **Agent Tools → MCP Servers** | Enable/disable MCPs (Chrome DevTools, grepai, custom) |
| **Integrations** | GitHub, GitLab, Azure DevOps, Linear, Jira, Teams |
| **Kanban** | Custom columns, automations |
| **Memory** | Graphiti activation, embedder provider |
| **Appearance** | Theme, language, font |
| **Security** | Allowlist, sandbox settings |
| **Diagnostics** | Connection tests, dependency versions |

---

## Next step

➡️ [Create a spec — from request to validated specification](Creating-a-Spec)
