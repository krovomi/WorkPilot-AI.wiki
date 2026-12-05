# Advanced features

> 🌍 **English translation is auto-generated on release.** See the [French version](Advanced-Features.fr) for the current complete page.

Mission Control, Arena Mode, Self-Healing, Voice Control, Batch Review Wizard, Multi-repo orchestration.

<!-- AUTOGEN:NARRATIVE:START -->
## Advanced Features

Beyond planning and building tasks, WorkPilot AI layers several advanced capabilities onto the core pipeline for teams that need more control, scale or insight into how agents work.

**Orchestration at scale.** Mission Control groups queued specs into *execution waves* that share no files, computed from plans, worktrees and git history, then runs them wave by wave with no model call needed. Auto-compose assembles a crew of agents from a description or template, mixing providers and models filtered by capability and cost, and reassigns stuck agents mid-run. **Swarm mode** builds a plan's subtasks in parallel worktrees, merging each wave into the task branch. **Best-of-N** builds a task 2–4 times on different engines and keeps the best result, with an arbiter for divergent outcomes.

**Engine comparison and visibility.** Arena and Bounty Board compare engines head-to-head; Repo bench measures them against your own past tasks. **Agent Replay** records and shares sessions (as a `.wpreplay` bundle or a standalone HTML/video export), with secrets and reasoning optionally masked.

**Resilience and safety.** Cost budgets, a circuit breaker, and a global kill switch stop runaway or repeating agents. Governance lives in `workpilot.policy.yaml` (allowed hours, forbidden paths, token budgets), enforced identically across every provider.

**Self-improving agents.** A shared Obsidian-based memory vault, journalled and reversible, feeds lessons back into specs, plans, code and QA. A **personal coach** learns individual coding style from git history; self-healing agents bisect CI failures and group production incidents.

| Feature | Purpose |
|---|---|
| Mission Control | Parallel wave-based orchestration |
| Swarm mode | Parallel subtask builds, merged per wave |
| Best-of-N | Multiple engines, best result kept |
| Agent Replay | Shareable recorded sessions |
| Shared memory | Cross-session lessons learned |
| Policy-as-code | Enforced guardrails across providers |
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
