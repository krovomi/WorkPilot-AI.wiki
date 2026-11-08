# Advanced features

> 🌍 **English translation is auto-generated on release.** See the [French version](Advanced-Features.fr) for the current complete page.

Mission Control, Arena Mode, Self-Healing, Voice Control, Batch Review Wizard, Multi-repo orchestration.

<!-- AUTOGEN:NARRATIVE:START -->
## Advanced Features

WorkPilot AI goes well beyond a simple plan-code-review loop. Several features let the pipeline adapt to risk, cost, and scale.

**Build strategies** — **Best-of-N** builds a task 2–4 times in parallel across different providers/models/efforts and ranks the results on finished build, QA, goal, diff size, and cost, letting you pick the winner (nothing merges automatically). **Goal Mode** ties completion to a protected command (e.g. `dotnet test` exiting 0) rather than reviewer judgment. **Automatic Split into Small PRs** breaks an oversized plan into "Part k/N" cards with ceilings per task kind, running independent parts in parallel and dependent ones stacked. **Stacked Tasks** let a task build on a not-yet-merged prerequisite's branch, rebasing and retargeting as needed.

**Quality gates after QA** — `deps-exist` checks every added package against its public registry to catch invented/slopsquatted names; `tests-bite` plants faults in the task's own lines to verify tests actually catch regressions; `proof-checks` runs formal verifiers (Dafny, Lean, Verus, F*) when configured. Unverifiable checks return "unknown," never a false green.

**Oversight and review depth** — **Cross Review** has a second AI engine independently judge the diff against the spec; **Guided Review** organizes the diff by subtask with inline, trackable comments; **PR Follow-Through** keeps pushing fixes for red CI checks or unresolved review threads until the PR is mergeable.

| Feature | Purpose |
|---|---|
| Best-of-N | Compare N parallel builds, pick a winner |
| Goal Mode | Objective completion via a test command |
| Task Split / Stacked Tasks | Manage PR size and dependencies |
| Hard Gates (deps-exist, tests-bite, proof-checks) | Post-QA safety nets |
| Cross Review / Guided Review | Independent and structured human oversight |

Supporting infrastructure includes an **OS Sandbox** (bubblewrap/Seatbelt) isolating agent commands, **GenAI Traces** (OTLP spans for every provider), **Provenance Dossiers** and **Agent Trace** records attributing AI-written code, and **Requirement Traceability** linking spec requirements to files and tests throughout the build.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Contributing](Contributing)
