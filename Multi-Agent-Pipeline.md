# Multi-agent pipeline

> 🌍 **English translation is auto-generated on release.** See the [French version](Multi-Agent-Pipeline.fr) for the current complete page.

The pipeline chains specialized agents: **Spec Creator → Planner → Coder → QA Reviewer → QA Fixer**. This page details each phase, the data they exchange, and tier-based phase counts.

<!-- AUTOGEN:NARRATIVE:START -->
## Multi Agent Pipeline

WorkPilot AI turns a plain-language task description into a reviewed pull request through a fixed chain of specialized agents, each running in its own git worktree so the main branch stays untouched until a human merges:

| Stage | Role |
|---|---|
| Spec | Turns the description into a specification, with clarification points flagged where needed |
| Planner | Breaks the spec into subtasks and files to touch; a human may approve the plan |
| Coder | Implements the plan, and can launch its own subagents for parts of the work |
| QA reviewer | Checks the result against acceptance criteria |
| QA fixer | Applies fixes until QA approves, within an iteration budget tied to the task's effort level |
| Human review | A person reviews the diff before anything reaches the real project |
| Merge | Changes land only via a pull request |

Each task can run on a different AI provider, model and effort level — even changed mid-task — since what a provider can do is declared in `capabilities/providers.yaml`. A task larger than its review ceiling is split automatically into several small, stacked pull requests rather than one large diff.

Beyond the core chain, the pipeline supports:

- **Best-of-N**: building the same task multiple times on different engines, with an arbiter when the results diverge, and a human making the final choice — nothing is merged automatically.
- **Multi-repo tasks**: changes propagate across dependent repositories, one Kanban card per repo, each starting only after the previous one passes QA.
- **Proof over opinion**: after QA, the changed app is actually started and exercised (web, Electron, mobile emulator, API, or Windows desktop), with hard gates checking for invented dependencies and tests that don't really test anything.
- **PR follow-through**: a red CI check or a review comment on the task's pull request is routed back to the QA fixer automatically, never force-pushed or merged without review.

Specialized agents beyond the core pipeline — test generation, refactoring, accessibility, i18n, documentation drift, migrations, and more — always commit their output to a reviewable branch rather than writing directly into the user's project folder.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Specialized agents](Specialized-Agents)
