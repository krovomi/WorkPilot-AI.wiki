# Multi-agent pipeline

> 🌍 **English translation is auto-generated on release.** See the [French version](Multi-Agent-Pipeline.fr) for the current complete page.

The pipeline chains specialized agents: **Spec Creator → Planner → Coder → QA Reviewer → QA Fixer**. This page details each phase, the data they exchange, and tier-based phase counts.

<!-- AUTOGEN:NARRATIVE:START -->
The Multi-Agent Pipeline is the engine of WorkPilot AI's autonomous development: a task moves through **spec → planner → coder → QA reviewer → QA fixer → human review → merge**, running end-to-end without manual intervention beyond approvals, inside an isolated git worktree so the main branch is never at risk.

## Pipeline Stages

| Stage | Agent | Role |
|---|---|---|
| Planning | **Planner** | Assesses complexity, breaks the task into phased subtasks, traces dependencies |
| Implementation | **Coder** | Implements features, can spawn parallel SDK subagents for context-aware work |
| Validation | **QA Reviewer** | Checks the implementation against acceptance criteria |
| Resolution | **QA Fixer** | Automatically detects and fixes issues the reviewer flags, looping until approved or a budget is hit |
| Integration | — | Semantic (AI-powered) merge resolves conflicts when the worktree returns to main |

## Task Kind Drives the Workflow

A card's **type** (`feature`, `bug_fix`, `hotfix`, `investigation`, `run`, `refactoring`, `test`, `docs`, `spike`) is classified without a model call, shown on the card, and selects which declarative workflow (`workflows/<name>/workflow.yaml`) actually runs. For example: a `bug_fix` reproduces the failure before fixing it, an `investigation` only produces a report with no code written, and a `run` requires a human-reviewed procedure before Python executes it behind the command allowlist, pausing before anything irreversible.

## Specialized Subagents

Beyond the core pipeline, a **single registry** (`apps/backend/agents/subagents/`) composes a per-session roster — phase defaults (e.g. `code-reviewer`, `test-runner` for the coder), language overlays, and caller-supplied reviewers — capped at 7 per session. On Claude this uses the SDK's native subagent support; other providers emulate it via a `delegate` tool with a scoped child session; CLI-based providers bring their own tools instead.

## Isolation and Safety

Every task executes in a dedicated git worktree, with agent actions constrained to the OS sandbox, filesystem restrictions scoped to the project, and a dynamic command allowlist — so the pipeline can act autonomously without touching the user's main branch or exceeding its declared tool rights.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Specialized agents](Specialized-Agents)
