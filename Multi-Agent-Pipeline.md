# Multi-agent pipeline

> 🌍 **English translation is auto-generated on release.** See the [French version](Multi-Agent-Pipeline.fr) for the current complete page.

The pipeline chains specialized agents: **Spec Creator → Planner → Coder → QA Reviewer → QA Fixer**. This page details each phase, the data they exchange, and tier-based phase counts.

<!-- AUTOGEN:NARRATIVE:START -->
## Multi-Agent Pipeline

WorkPilot AI runs every task through a specialized chain of agents rather than a single monolithic model call. For a standard feature, the sequence is:

**Planner → Coder → QA Reviewer → QA Fixer → human review → merge**

The Planner assesses complexity and breaks work into phased subtasks with dependency analysis. The Coder implements the change with context-aware prompting and can spawn its own parallel subagents for focused work. The QA Reviewer validates the implementation against acceptance criteria, and the QA Fixer automatically resolves issues it finds — looping until the build is approved or a budget of passes is exhausted, at which point a persistent problem escalates to a human rather than looping forever.

Every task runs in its own isolated git worktree, so the main branch is never touched until a human-reviewed, AI-assisted semantic merge brings the work back in.

The pipeline isn't fixed: a card's task kind (`feature`, `bug_fix`, `hotfix`, `investigation`, `run`, `refactoring`, `test`, `docs`, `spike`) selects a declarative workflow that changes which phases actually run:

| Kind | What's different |
|---|---|
| `bug_fix` / `hotfix` | Starts with reproducing the failure before any fix |
| `investigation` | Produces a report only — no code is written |
| `run` | A human-reviewed procedure, then executed by Python behind the command allowlist, pausing before irreversible steps |
| `refactoring` | Gated so the diff never touches test files |
| `docs` | A proofread pass against the code, no QA loop |
| `spike` | Compares approaches and produces a disposable prototype plus a verdict |

Beyond the core four agents, WorkPilot ships specialized agents for test generation, refactoring, documentation, framework migration, and release coordination, plus a Memory Manager that gives every agent a shared, persistent brain across sessions. Subagents spawned mid-pipeline (code reviewers, test runners, security auditors, etc.) are drawn from a capped roster and run natively on Claude, emulated via delegation on other providers, or supplied directly by CLI-based agents — keeping each agent limited to the tools its type declares, on every provider.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Specialized agents](Specialized-Agents)
