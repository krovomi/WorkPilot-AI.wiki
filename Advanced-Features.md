# Advanced features

> 🌍 **English translation is auto-generated on release.** See the [French version](Advanced-Features.fr) for the current complete page.

Mission Control, Arena Mode, Self-Healing, Voice Control, Batch Review Wizard, Multi-repo orchestration.

<!-- AUTOGEN:NARRATIVE:START -->
## Advanced Features

WorkPilot AI goes beyond a simple code-generation loop with features aimed at teams running many agents across real production workflows.

**Scaling and orchestration.** Mission Control groups queued specs into *execution waves* that share no files, computed from plans, worktrees, git history and cross-imports — no model is called for this. It can also auto-compose a crew of agents from a description or session template, mixing providers and models, reassigning stuck agents to bigger models or helper agents on the fly. Swarm mode builds a plan's subtasks in parallel worktrees, merging each wave into the task branch. Large tasks split automatically into small, stacked pull requests, and Best-of-N builds a task on 2–4 engines and keeps the best result.

**Verification beyond the happy path.** Plan rehearsal replays a spec's plan before building; after QA, a red-team agent tries to break the result, and a migration guard checks what database migrations would do in production. Runtime verification produces proof videos compared against the base branch, hard gates catch invented packages and toothless tests, and REA inspects the built artifact for exposed APIs without running it.

**Specialized agents** handle test generation, flaky-test detection, refactoring, docs drift, accessibility (WCAG 2.2), i18n, API contracts, compliance evidence, notebooks, and self-healing on CI failures — each proposing fixes on a review branch only.

| Feature | Purpose |
|---|---|
| Mission Control | Parallel multi-agent execution in conflict-free waves |
| Swarm mode | Parallel subtask builds merged wave by wave |
| Best-of-N | Multiple engine attempts, best kept |
| Red team / migration guard | Adversarial and data-safety checks post-QA |
| Shared memory (Obsidian vault) | Cross-session, cross-provider learning with full audit history |
| Pixel Office / Agent Replay | Visualizing agent work and sharing recorded sessions |

**Shared memory** keeps a project-wide vault that every agent reads and writes, with every change to it journaled, reversible, and reviewable — feeding lessons back into specs, plans, code and QA over time.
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
