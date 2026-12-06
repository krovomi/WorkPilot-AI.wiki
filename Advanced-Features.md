# Advanced features

> 🌍 **English translation is auto-generated on release.** See the [French version](Advanced-Features.fr) for the current complete page.

Mission Control, Arena Mode, Self-Healing, Voice Control, Batch Review Wizard, Multi-repo orchestration.

<!-- AUTOGEN:NARRATIVE:START -->
## Advanced Features

Beyond the core plan-code-review-merge pipeline, WorkPilot AI offers several capabilities for scaling and customizing how tasks are built:

| Feature | What it does |
|---|---|
| **Swarm mode** | Builds a plan's subtasks side by side, each in its own worktree, merging into the task's branch after each wave |
| **Best-of-N** | Builds a task 2–4 times on different engines and keeps the best result, with an arbiter when variants disagree |
| **Automatic split & stacked tasks** | Splits large tasks into small, grouped pull requests, stacking them when they depend on each other |
| **Multi-repo changes** | Applies one change across several repositories |
| **Plan rehearsal** | Replays a spec's plan over the base branch before building |
| **Red team** | After QA, an agent tries to break what the task built |
| **Migration guard** | Reports what a task's database migrations would do to production, for any stack |
| **Goal mode** | Marks a task done only when a command (e.g. `dotnet test`) exits successfully |
| **Cross review** | A second AI engine independently reviews the work |
| **Code mode** | A provider can write a single JavaScript `run_script` whose tool calls still pass through the same security checks |

**Mission Control** lets several agents work toward one goal at once: specs are grouped into non-conflicting "waves" based on their plans and file overlap, then run wave by wave in merge order, with auto-composed crews mixing providers and models under a budget.

**Approval tiers** (N0–N3) classify every pull request by risk — low-risk PRs merge automatically once green, higher-tiered ones wait for human approval. Dependabot and Renovate PRs get an **express lane** with no task and no model involved.

**Runtime verification** starts and drives the actual app (web, Electron, mobile, API, or Windows desktop) after QA, capturing proof videos and comparing against the base branch, backed by **hard gates** that catch invented packages, toothless tests, and broken formal proofs.

Specialized agents extend this further: a flaky test detective, refactorer, accessibility auditor, i18n checker, API contract watcher, migration agent, and a self-healing system that bisects CI failures and groups production errors into incidents — all proposing fixes on review branches, never writing directly to your project.
<!-- AUTOGEN:NARRATIVE:END -->

---

## Swarm mode

When **Settings → Swarm Mode** is on, the subtasks the plan allows to run side by side are built at the same time, each in its own worktree, and merged into the task's branch after each wave; a subtask in conflict goes back to the task's coder. Design: [swarm.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/swarm.md).

## Execution waves (Mission Control)

Mission Control groups the specs waiting in the backlog and the queue into waves that share no file, from their plans and from what their worktrees already changed, in any language (a dependency manifest or a lockfile weighs more). It shows the plan wave by wave, the merge order, the riskiest pairs, dependency cycles and a spec drifting outside its plan; **Run in the optimal order** starts each wave through the usual task start, each task with its own provider, within the project's parallel tasks, and replans the rest after each wave. No model is called. Design: [execution-waves.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/execution-waves.md).

## Pair programming with an AI participant

In a Pair Programming room, **Invite the AI** adds WorkPilot AI, which answers each message with the provider and model chosen for the page (every provider). It reads the conversation and the room's file, chosen in the open project; a code block it proposes shows as a suggestion on that file, never written. The room says it stays on this computer. On a server project, a team chat message that mentions `@ia` gets an AI reply, marked 🤖, computed by its author's app with the provider of their Insights page.

## Sharing an agent replay

A recorded session exports as a `.wpreplay` file a teammate imports into their WorkPilot (and compares with one of theirs), or as one HTML page anyone opens without installing anything. Secrets and local folders are always masked; reasoning, token counts and costs, and file contents leave only if you say so. Annotated bookmarks mark the steps of a finished session and travel with it. Design: [replay-sharing.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/replay-sharing.md).

## Code migration

The **Code migration** page (Toolbox) analyses a framework, version or language migration on any stack and shows the source stack, the target (the last stack named in the sentence), whether the plan is known, its risk, phases and steps. **Create the Kanban task** puts that plan in the task's description, and the task migrates in an isolated worktree. A stack that keeps its framework is planned by its languages (a React app moved from JavaScript to TypeScript, a Java service converted to Kotlin).

![Code migration](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/code-migration.png)

## Code mode

Instead of one tool call per turn, an agent can write a short script. For the providers of the WorkPilot loop, `run_script` runs one JavaScript script under Node (no `process`, `require`, `fetch` or `eval`) and every call it makes goes back through the same tool checks as a direct call. For a Claude task, in its worktree and in the agent terminals, Claude Code's own REPL can be turned on. Off by default; Settings offers off, auto or on, and a task or a single phase can choose. Design: [code-mode.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/code-mode.md).

---

➡️ Continue: [Contributing](Contributing)
