# Multi-agent pipeline

> 🌍 **English translation is auto-generated on release.** See the [French version](Multi-Agent-Pipeline.fr) for the current complete page.

The pipeline chains specialized agents: **Spec Creator → Planner → Coder → QA Reviewer → QA Fixer**. This page details each phase, the data they exchange, and tier-based phase counts.

<!-- AUTOGEN:NARRATIVE:START -->
Based on the source documents, here's the content for the Multi Agent Pipeline section:

Every task in WorkPilot AI runs through a chain of specialized agents, each isolated in its own git worktree so the main branch stays untouched until a human reviews and merges the result.

## The pipeline

| Stage | What happens |
|---|---|
| Spec | The task description becomes a structured spec (complexity-tiered: simple, standard, complex) |
| Planner | The spec is broken into an implementation plan |
| Coder | Implements the plan; may launch its own subagents |
| QA reviewer | Checks the result against acceptance criteria |
| QA fixer | Applies fixes until QA approves |
| Human review | A pull request is opened for review |
| Merge | Approved changes land in the target branch |

The QA reviewer/fixer loop repeats within a budget set by the QA phase's effort (3 passes at `none` up to 20 at `ultrathink`, configurable via `WORKPILOT_QA_MAX_ITERATIONS`). An issue that keeps recurring escalates to a human via `QA_ESCALATION.md` before the budget is exhausted.

## Orchestration features

- **Any engine, per task**: provider, model and effort can be changed per task, even mid-task, with capabilities declared in `capabilities/providers.yaml`.
- **Swarm mode**: builds the subtasks a plan allows side by side, each in its own worktree, merged into the task's branch after each wave.
- **Execution waves (Mission Control)**: backlog specs are grouped into waves that share no files, then run wave after wave in merge order.
- **Automatic split**: tasks too large for review limits split into small, grouped pull requests, including stacked tasks that depend on each other.
- **Best-of-N**: builds a task 2–4 times on different engines and keeps the best, with an arbiter when variants diverge.
- **Steering**: a running task can receive a message that reaches the next coding or QA session without pausing it.
- **Interactive controls**: pause, resume, or inject instructions via `PAUSE` and `HUMAN_INPUT.md` files, applied once and archived with a timestamp.

The CLI (`run.py`, `spec_runner.py`) exposes the same pipeline for headless or CI use, with full reference in `docs/CLI-USAGE.md`.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Specialized agents](Specialized-Agents)
