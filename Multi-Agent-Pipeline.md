# Multi-agent pipeline

> 🌍 **English translation is auto-generated on release.** See the [French version](Multi-Agent-Pipeline.fr) for the current complete page.

The pipeline chains specialized agents: **Spec Creator → Planner → Coder → QA Reviewer → QA Fixer**. This page details each phase, the data they exchange, and tier-based phase counts.

<!-- AUTOGEN:NARRATIVE:START -->
The Multi-Agent Pipeline is WorkPilot AI's core build loop: a chain of specialized agents carries a task from a plain-language description to a reviewed pull request, without a person driving each step.

## The pipeline

| Phase | Agent | What happens |
|---|---|---|
| Spec | — | The description is turned into a specification; complex features can route through a BMAD PRD step |
| Plan | **Planner** | Assesses complexity and breaks the work into subtasks with dependencies |
| Code | **Coder** | Implements the subtasks, able to spawn parallel subagents for scoped work |
| Review | **QA Reviewer** | Checks the implementation against acceptance criteria |
| Fix | **QA Fixer** | Automatically resolves issues the reviewer finds, looping until approved |
| Review & Merge | — | Human review, then merge via semantic conflict resolution |

Each task runs in an isolated git worktree, so the main branch is never touched until a human approves the merge.

## Adapting to the task

The pipeline isn't one-size-fits-all: the Kanban card's **kind** (`feature`, `bug_fix`, `hotfix`, `investigation`, `run`, `refactoring`, `test`, `docs`, `spike`…) selects a declarative workflow that changes what actually runs — a bug fix reproduces the issue before fixing it, an investigation produces a report with no code, a hotfix skips documentation preflight, and a refactoring is gated so no tests are touched.

## Subagents

Rather than each agent declaring its own helpers, specialized subagents (code reviewer, test runner, architecture analyst, dependency tracer, security auditor…) come from a single registry and are composed into a *roster* per phase, with language- and mobile-specific overlays layered in as needed, capped at 7 per session. This roster reaches the model differently depending on the provider: natively via the Claude Agent SDK's own subagent mechanism, emulated through a `delegate` tool and child sessions for other providers, or not at all for CLI-based agents that bring their own tools.

## Guarantees

Every agent is restricted to the tools declared for its type, on every provider, and runs under an OS sandbox (bubblewrap/Seatbelt) that confines writes to the task's worktree and filters network access. The pipeline can run up to 12 agent terminals in parallel for simultaneous builds, and progress is visible live on the Kanban board and in Mission Control.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Specialized agents](Specialized-Agents)
