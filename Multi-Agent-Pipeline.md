# Multi-agent pipeline

> 🌍 **English translation is auto-generated on release.** See the [French version](Multi-Agent-Pipeline.fr) for the current complete page.

The pipeline chains specialized agents: **Spec Creator → Planner → Coder → QA Reviewer → QA Fixer**. This page details each phase, the data they exchange, and tier-based phase counts.

<!-- AUTOGEN:NARRATIVE:START -->
## Multi-Agent Pipeline

Every build runs through a fixed sequence of specialized agents, coordinated end-to-end without manual intervention between phases: **spec → planner → coder → QA reviewer → QA fixer → human review → merge**. Each task executes inside an isolated git worktree, so the main branch stays untouched while agents work.

| Phase | Agent | Responsibility |
|---|---|---|
| Planning | **Planner** | Assesses complexity, breaks the task into subtasks, analyzes dependencies |
| Implementation | **Coder** | Implements the plan, can spawn parallel subagents for context-aware work |
| Validation | **QA Reviewer** | Checks the implementation against acceptance criteria |
| Fixing | **QA Fixer** | Automatically resolves issues the reviewer flags |

The QA step runs as a loop: the Reviewer validates against acceptance criteria, and if issues are found, the Fixer applies corrections and the cycle repeats until the build is approved — all before a human ever looks at the diff.

Coder sessions can launch their own subagents (code reviewer, test runner, architecture analyst, and language- or stack-specific specialists) to parallelize and deepen the work within a single phase, up to a cap of 7 subagents per session. The whole pipeline supports up to 12 simultaneous agent terminals, so multiple tasks or subagents can run in parallel.

Complexity drives how much of the pipeline runs: a **Simple** task completes in 3 phases, a **Standard** task in 6, and a **Complex** task in 8 — with the planner deciding the tier automatically based on files touched, services involved, and external integrations required.

Once QA approves, the task moves to **human review** via a guided, PR-first flow with a Definition-of-Done checklist, before AI-powered semantic merge integrates the worktree back into the main branch.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Specialized agents](Specialized-Agents)
