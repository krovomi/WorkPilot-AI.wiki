# Multi-agent pipeline

> 🌍 **English translation is auto-generated on release.** See the [French version](Multi-Agent-Pipeline.fr) for the current complete page.

The pipeline chains specialized agents: **Spec Creator → Planner → Coder → QA Reviewer → QA Fixer**. This page details each phase, the data they exchange, and tier-based phase counts.

<!-- AUTOGEN:NARRATIVE:START -->
## Multi-Agent Pipeline

Every task in WorkPilot AI runs through an autonomous pipeline — **spec → Planner → Coder → QA Reviewer → QA Fixer → human review → merge** — executed inside a dedicated, isolated git worktree so the main branch stays untouched until a human approves the result.

| Stage | Role |
|---|---|
| **Planner** | Assesses complexity and breaks the task into a phased subtask plan with dependency analysis |
| **Coder** | Implements the plan, context-aware, and can spawn parallel subagents for specialized work |
| **QA Reviewer** | Validates the implementation against acceptance criteria |
| **QA Fixer** | Automatically detects and resolves issues the reviewer flags, looping until approved or until a pass/spend budget is reached |

The actual workflow that runs depends on the card's **task kind** (`feature`, `bug_fix`, `hotfix`, `investigation`, `run`, `refactoring`, `test`, `docs`, `spike`), decided without a model call and shown on the card. Each kind maps to its own declarative workflow: a bug is reproduced before it's fixed, an investigation only writes a report with no code touched, a RUN is a reviewed procedure executed behind the command allowlist with a pause before anything irreversible, and so on.

Beyond the core four, the registry adds specialized agents for test generation, refactoring, documentation, framework migration, and release coordination, plus a **Memory Manager** — a shared Obsidian-vault "brain" that every agent reads and writes across sessions.

Subagents aren't declared per-agent: they come from a single registry (phase defaults, language overlays, mobile overlay, caller-supplied PR reviewers, capped at 7 per session) and reach the model differently depending on the provider — natively via the Claude Agent SDK's `agents=` mechanism, emulated through a `delegate` tool and child session on other providers, or not at all for CLI-based providers that bring their own tools.

Up to 12 agent terminals can run in parallel, and the whole pipeline is visible in real time through the Kanban board and the Mission Control dashboard.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Specialized agents](Specialized-Agents)
