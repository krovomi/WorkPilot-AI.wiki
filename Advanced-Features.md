# Advanced features

> 🌍 **English translation is auto-generated on release.** See the [French version](Advanced-Features.fr) for the current complete page.

Mission Control, Arena Mode, Self-Healing, Voice Control, Batch Review Wizard, Multi-repo orchestration.

<!-- AUTOGEN:NARRATIVE:START -->
## Advanced Features

Beyond the core plan-code-review-merge loop, WorkPilot AI offers several ways to scale and sharpen how tasks get built.

**Orchestration at scale.** Mission Control runs several agents toward one goal, with auto-compose suggesting a crew from a description, spec or session template, mixing providers and models within a budget. Execution waves group backlog specs that touch no shared files and run them in merge order with no model calls involved. Swarm mode builds a plan's subtasks side by side, each in its own worktree. Agent terminals let up to 12 sessions run by hand in parallel, and Arena, Bounty Board and Repo bench compare engines on real or past tasks.

**Build quality controls.**

| Feature | What it does |
|---|---|
| Best-of-N | Builds a task 2–4 times on different engines, keeps the best (arbiter if variants diverge) |
| Plan rehearsal | Replays a spec's plan over the base branch before building |
| Red team | Tries to break what the task built, after QA |
| Migration guard | Predicts what a task's database migrations would do in production |
| Cross review | A second engine reviews the first's work |
| Goal mode | Task is "done" when a given command exits 0 |

**Split and ship.** Large tasks split automatically into small, grouped pull requests, which can stack when they depend on each other; multi-repo changes span several repositories from one task.

**Verification.** Runtime verification produces proof videos and compares results against the base branch. Hard gates catch invented packages, toothless tests and check formal proofs. REA inspects what a build exposes without running it, and on .NET flags broken public APIs.

**Specialized agents and self-healing.** Dedicated agents handle test generation, flaky-test detection, refactoring, docs drift, accessibility, i18n, API contracts, compliance evidence, notebooks, migrations and technical debt — their fixes land only on review branches. Self-healing tracks per-file risk trends, groups production errors across monitoring tools into single incidents, and bisects CI failures to the first bad commit.

**Device and browser coverage.** The App Emulator's device matrix renders a page across multiple devices at once, under throttled network/CPU conditions, flagging common responsive bugs. The Browser Agent recorder turns a manually driven session into a Playwright, Cypress, Selenium or WebdriverIO test.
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
