# Advanced features

> 🌍 **English translation is auto-generated on release.** See the [French version](Advanced-Features.fr) for the current complete page.

Mission Control, Arena Mode, Self-Healing, Voice Control, Batch Review Wizard, Multi-repo orchestration.

<!-- AUTOGEN:NARRATIVE:START -->
## Advanced Features

WorkPilot AI goes beyond a single plan-build-validate cycle with a set of advanced capabilities for orchestration, verification, and reliability.

**Build confidence and verification.** Rather than trusting QA opinions alone, **Goal Mode** lets a task be marked done only when a specified command exits 0, with protected test files and capped fix passes. The **Runtime Verification** phase launches the changed app itself (web, Electron, mobile, API, or Windows UI Automation), reads errors, fixes them, and keeps proof the app reaches the state the task describes. **Best-of-N** builds a task 2–4 times across different providers/models/efforts in separate worktrees, ranking results on finished build, QA, cost, and diff size — you choose which to keep.

**Orchestration and resilience.** **Declarative Workflows** describe a build as YAML phases resolved against effort level, provider capability, and task kind; each Kanban task kind (`bug_fix`, `hotfix`, `investigation`, `run`, `refactoring`, etc.) picks its own workflow automatically. **Pause & Resume** and **Hot-Swap LLM** let a task be suspended and continued later, optionally on a different provider, with context replayed.

**Multi-agent orchestration views:**

| Feature | Purpose |
|---|---|
| Mission Control | Live multi-agent dashboard: status, tokens, file changes |
| Agent Replay & Debug | Step-by-step session replay with diffs and breakpoints |
| Decision Logger | Visualizes agent decision trees and trade-offs |
| Consensus Arbiter | Reconciles conflicting security/QA verdicts |
| Agent Coach | Suggests cheaper models/efforts from real usage |

**Follow-through and automation.** **PR Follow-Through** keeps driving an open PR until merge: red checks or unresolved review threads route to the QA fixer, with verified commits and no forced pushes. **Automations** turn events (a labeled issue, red CI, a schedule) into draft Kanban cards under a daily cap. **Needs You** surfaces moments a task is waiting on a human, via desktop, ntfy, or Telegram — including one-shot plan approval from Telegram.

**Observability.** **GenAI Traces** emit OpenTelemetry spans for every provider's agent and tool calls (no prompt content), and **Repo Bench** replays finished cards against prior commits to calibrate which provider/model/effort combination actually resolves your project's work.

**Isolation.** All of this runs under an **OS Sandbox** (bubblewrap on Linux, Seatbelt on macOS) confining writes to the task's worktree and filtering network access to approved hosts.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Contributing](Contributing)
