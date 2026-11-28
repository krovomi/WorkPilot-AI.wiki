# Multi-agent pipeline

> 🌍 **English translation is auto-generated on release.** See the [French version](Multi-Agent-Pipeline.fr) for the current complete page.

The pipeline chains specialized agents: **Spec Creator → Planner → Coder → QA Reviewer → QA Fixer**. This page details each phase, the data they exchange, and tier-based phase counts.

<!-- AUTOGEN:NARRATIVE:START -->
## Multi Agent Pipeline

Every task in WorkPilot AI runs through a fixed chain of specialized agents rather than a single model call: **spec → planner → coder → QA reviewer → QA fixer → human review → merge**. Each stage has a narrow job, and the coder stage can itself launch subagents for focused sub-work.

| Stage | Role |
|---|---|
| Spec | Turns a described goal into a written specification, scoped by complexity (simple, standard, complex) |
| Planner | Breaks the spec into an implementation plan, split into subtasks |
| Coder | Implements the plan, may launch subagents for parts of the work |
| QA Reviewer | Checks the result against acceptance criteria, writes a fix request if needed |
| QA Fixer | Applies fixes; the reviewer/fixer loop repeats within a budget tied to the QA phase's effort setting |
| Human review | A pull request is opened for the user to review the diff |
| Merge | Changes land once approved |

Each task executes in its own isolated git worktree, so the main branch stays untouched until a pull request is reviewed and merged; the worktree is removed afterward. The pipeline is provider-agnostic — the AI provider, model and effort level can be chosen or changed per task, even mid-task — and the same chain underlies related modes like **Swarm mode** (building independent subtasks in parallel worktrees, merged wave by wave), **automatic task splitting** into small pull requests, and **Best-of-N** (building a task multiple times across engines and keeping the best result).

QA validation itself loops: the reviewer checks acceptance criteria, writes `QA_FIX_REQUEST.md` on failure, and the fixer applies corrections until approval, bounded by an iteration budget that scales with the configured QA effort (from 3 passes at `none` up to 20 at `ultrathink`). An issue that recurs past that budget escalates to a human via `QA_ESCALATION.md` rather than looping indefinitely.

Agent behavior throughout the pipeline is constrained by declared tool permissions per agent type, enforced across every supported AI provider, and all LLM calls route through a single client factory rather than calling provider SDKs directly.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Specialized agents](Specialized-Agents)
