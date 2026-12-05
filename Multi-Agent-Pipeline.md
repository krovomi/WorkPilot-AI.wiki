# Multi-agent pipeline

> 🌍 **English translation is auto-generated on release.** See the [French version](Multi-Agent-Pipeline.fr) for the current complete page.

The pipeline chains specialized agents: **Spec Creator → Planner → Coder → QA Reviewer → QA Fixer**. This page details each phase, the data they exchange, and tier-based phase counts.

<!-- AUTOGEN:NARRATIVE:START -->
## Pipeline Stages

Every task moves through a fixed chain of agents, each working inside its own isolated git worktree so the main branch stays untouched until a human merges the result:

| Stage | What happens |
|---|---|
| **Spec** | The task description is turned into a spec (requirements, context, implementation plan), with complexity tiers (Simple, Standard, Complex) determining how many discovery phases run. |
| **Planner** | Breaks the spec into subtasks and files to touch. |
| **Coder** | Implements the plan, and may launch its own subagents for parts of the work. |
| **QA reviewer / QA fixer** | The reviewer checks acceptance criteria; the fixer applies corrections in a loop, within an iteration budget tied to the QA phase's effort, escalating to a human if an issue keeps recurring. |
| **Human review** | The diff is reviewed, with line comments routed back to the fixer. |
| **Merge** | Changes land via a pull request; the worktree is removed once it merges. |

## Orchestration

Beyond the single-task chain, WorkPilot AI can run several agents at once:

- **Swarm mode** builds the subtasks a plan allows side by side, each in its own worktree, merging into the task's branch after each wave.
- **Execution waves (Mission Control)** group queued specs into waves that share no files — determined from their plans, worktrees, git history and cross-imports — then run them wave by wave at the project's parallelism, with no model call needed and resumable after an interruption.
- **Mission Control auto-compose** assembles a crew of agents from a description or session template, mixing providers and models under a budget, reassigning stuck agents to another provider or model as needed.
- **Best-of-N** builds a task multiple times on different engines and keeps the best variant, with an arbiter when outcomes diverge; **cross review** adds a second engine's review pass.

Specialized agents (test generator, refactorer, docs, accessibility, i18n, migration, self-healing, and others) commit their work only to review branches, never directly to the user's folder.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Specialized agents](Specialized-Agents)
