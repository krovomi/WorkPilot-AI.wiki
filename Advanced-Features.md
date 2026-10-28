# Advanced features

> 🌍 **English translation is auto-generated on release.** See the [French version](Advanced-Features.fr) for the current complete page.

Mission Control, Arena Mode, Self-Healing, Voice Control, Batch Review Wizard, Multi-repo orchestration.

<!-- AUTOGEN:NARRATIVE:START -->
## Advanced Features

Beyond the core Planner → Coder → QA Reviewer → QA Fixer pipeline, WorkPilot AI includes a set of advanced capabilities for multi-agent orchestration, build verification, and risk reduction.

**Orchestration and observability.** Mission Control provides a NASA-style dashboard for running multiple agents in parallel (up to 12 terminals), with live token consumption, file changes, and per-agent reasoning. Agent Replay & Debug lets you step through any past session with timeline navigation, diffs, breakpoints, and token heatmaps, while the Decision Logger visualizes agent decision trees in real time.

**Build confidence features.**

| Feature | What it does |
|---|---|
| Runtime Verification | Launches the changed app, reads errors, fixes and relaunches, and keeps a proof of the task's acceptance state — across web, Electron, mobile, API, and Windows UI Automation targets |
| Goal Mode | Declares a task done only when a command (e.g. `dotnet test`) exits 0, with protected test files and a capped fix/spend budget |
| Best-of-N | Builds a task 2–4 times, each in its own worktree with a different provider/model/effort, ranked on objective metrics; nothing merges automatically |
| PR Follow-Through | Keeps driving an opened PR to merge: red checks or unresolved review threads route to the QA Fixer, commits are checked (no skipped tests, no CI edits), and pushes are never forced |

**Safety and transparency.** An OS Sandbox (bubblewrap on Linux, Seatbelt on macOS) confines agent commands to the task's worktree and filters network access; if no sandbox is available the card says so, and `WORKPILOT_SANDBOX=required` refuses to start. GenAI Traces emit OpenTelemetry spans (agent calls, token counts, tool calls) to any OTLP backend without ever including prompt content. Consensus Arbiter reconciles conflicting security/QA verdicts into one decision.

**Workflow flexibility.** Declarative Workflows (`workflow.yaml`) resolve build phases by effort level, provider capability, and task kind — a bug fix, investigation, or hotfix each follow a different path. Hot-Swap LLM allows switching provider, model, or effort mid-task, replaying context on the new engine. Pause & Resume preserves full context across suspended tasks, and Needs You surfaces blocking moments (plan approval, QA hand-off) via desktop, ntfy, or Telegram notifications.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Contributing](Contributing)
