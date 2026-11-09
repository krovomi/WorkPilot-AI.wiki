# Multi-agent pipeline

> 🌍 **English translation is auto-generated on release.** See the [French version](Multi-Agent-Pipeline.fr) for the current complete page.

The pipeline chains specialized agents: **Spec Creator → Planner → Coder → QA Reviewer → QA Fixer**. This page details each phase, the data they exchange, and tier-based phase counts.

<!-- AUTOGEN:NARRATIVE:START -->
## Multi Agent Pipeline

WorkPilot AI turns a task description into a reviewable pull request through a fixed chain of specialised agents, each handing off a concrete artifact to the next:

**spec → planner → coder → QA reviewer → QA fixer → human review → merge**

| Stage | Role |
|---|---|
| Spec | Turns the task description into requirements and context |
| Planner | Breaks the spec into a plan of subtasks |
| Coder | Implements the plan; may launch its own subagents |
| QA reviewer | Checks the result against acceptance criteria |
| QA fixer | Applies fixes until QA approves |
| Human review | A person reviews the diff |
| Merge | The approved change lands as a pull request |

Each task runs in its own **isolated git worktree**, so the main branch stays untouched until the work is merged — the worktree is removed once the task's pull request lands. The pipeline is **provider-agnostic**: the provider, model and effort level can be changed per task, even mid-task, and what each provider is capable of is declared centrally.

Beyond the core chain, the coder can delegate to specialised subagents (test generator, flaky test detective, refactorer, docs-and-drift checker, migration helper, release coordinator, self-healing on CI failures, technical debt tracker), and all agents share a common memory — a vault that every agent reads and writes across sessions and providers, so lessons from one build inform the spec, plan, code and QA of later ones.

Oversized plans are split automatically into smaller, dependent pull requests rather than one large change, and after QA, the app itself is started and exercised to produce runtime proof — rather than relying on agent self-report — before a change reaches human review.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Specialized agents](Specialized-Agents)
