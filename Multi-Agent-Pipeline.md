# Multi-agent pipeline

> 🌍 **English translation is auto-generated on release.** See the [French version](Multi-Agent-Pipeline.fr) for the current complete page.

The pipeline chains specialized agents: **Spec Creator → Planner → Coder → QA Reviewer → QA Fixer**. This page details each phase, the data they exchange, and tier-based phase counts.

<!-- AUTOGEN:NARRATIVE:START -->
Each task moves through a fixed chain of specialized agents, always inside its own isolated git worktree so the main branch stays untouched until a human merges:

| Stage | Role |
|---|---|
| Spec | Turns the description into requirements and context |
| Planner | Breaks the spec into a plan of subtasks |
| Coder | Implements the plan, and may launch its own subagents for parts of the work |
| QA Reviewer | Checks the result against acceptance criteria |
| QA Fixer | Applies fixes until QA approves |
| Human Review | A person reviews the diff |
| Merge | Changes land via a pull request |

The QA loop repeats within a budget tied to the QA phase's effort level (from 3 passes at `none` up to 20 at `ultrathink`, overridable up to 50), and an issue that keeps recurring escalates to a human before the budget runs out.

Beyond this core chain, several orchestration modes extend the pipeline:

- **Swarm mode** builds the subtasks a plan allows side by side, each in its own worktree, merging into the task's branch after every wave.
- **Execution waves** (Mission Control) group specs waiting in the backlog into batches that touch no shared files, then run them wave after wave in merge order.
- **Mission Control auto-compose** assembles a crew of agents from a description or template, mixing providers and models, with a cheaper crew option under a budget, and can move a stuck agent to another provider or add a helper agent mid-run.
- **Best-of-N** builds the same task two to four times on different engines and keeps the best result, using an arbiter when variants disagree.
- **Cross review** has a second engine independently check the work.

Every agent is restricted to the tools declared for its type, enforced on every AI provider, and a task bigger than its kind's review ceiling splits itself automatically into smaller, stacked pull requests.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Specialized agents](Specialized-Agents)
