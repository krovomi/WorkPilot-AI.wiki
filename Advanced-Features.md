# Advanced features

> 🌍 **English translation is auto-generated on release.** See the [French version](Advanced-Features.fr) for the current complete page.

Mission Control, Arena Mode, Self-Healing, Voice Control, Batch Review Wizard, Multi-repo orchestration.

<!-- AUTOGEN:NARRATIVE:START -->
## Advanced Features

WorkPilot AI's build pipeline goes well beyond a single plan-then-code loop. Large tasks split themselves automatically into small, grouped pull requests, and **stacked tasks** let dependent work queue on top of a parent card. **Best-of-N** builds the same task on two to four engines and keeps the strongest result, calling in an arbiter when the variants disagree. **Multi-repo** changes can run across several repositories, each on the provider, model and effort you choose per task.

Before anything is built, **plan rehearsal** replays the spec's plan against the base branch; after QA, a **red team** agent actively tries to break what was built, and a **migration guard** checks what the task's database migrations would do in production, across every stack. **Goal mode** treats a task as done only when a command you specify exits successfully, and **cross review** has a second AI provider independently check the diff against the spec.

Verification is proof-based, not opinion-based: runtime checks capture videos and compare behavior against the base branch, while hard gates catch invented packages, toothless tests, and unproven claims. Once merged, **PR follow-through** routes red CI checks or review threads back to the fixer — nothing is force-pushed or merged automatically. Every change carries **provenance**: which lines the AI wrote and with which model, a dependency SBOM, and requirement-to-test traceability.

| Capability | What it does |
|---|---|
| Automatic split / stacked tasks | Breaks big tasks into small, dependent PRs |
| Best-of-N | Builds a task on multiple engines, keeps the best |
| Multi-repo | Coordinates changes across several repositories |
| Red team / migration guard | Attacks the build; checks migration safety |
| Goal mode | Done when a command confirms it |
| Cross review | A second AI engine reviews the diff |
| Provenance | Tracks AI-written lines, dependencies, and test coverage |

On top of this, **guardrails as code** enforce a versioned, layered policy that agents cannot bypass — even inside isolated task worktrees — and every tool result is scanned for prompt injection before an agent ever reads it.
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
