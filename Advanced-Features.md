# Advanced features

> 🌍 **English translation is auto-generated on release.** See the [French version](Advanced-Features.fr) for the current complete page.

Mission Control, Arena Mode, Self-Healing, Voice Control, Batch Review Wizard, Multi-repo orchestration.

<!-- AUTOGEN:NARRATIVE:START -->
## Advanced Features

Beyond the core Planner → Coder → QA Reviewer → QA Fixer pipeline, WorkPilot AI layers in capabilities for running multiple builds at once, keeping those builds honest, and giving teams visibility into what agents are doing.

**Scale and reliability.** Up to 12 parallel agent terminals can run simultaneously, each task isolated in its own git worktree. **Best-of-N** builds the same task 2–4 times across different providers/models/efforts and ranks the results numerically — nothing merges automatically. **Goal Mode** ties completion to an actual passing command rather than a reviewer's opinion, with protected test files and capped passes/spend. The **Verify** phase launches the changed app itself (web/Electron via Chrome DevTools, mobile on an emulator, APIs via OpenAPI, Windows desktop apps via UI Automation), drives it to the required state, and keeps proof.

**Oversight and control.** **Pause & Resume** preserves context across interruptions, even across a provider switch. **Hot-Swap LLM** lets you change provider, model, or effort mid-task. **PR Follow-Through** keeps pushing a task's PR toward merge — routing red checks or review threads to the QA Fixer — without ever force-pushing or merging itself. **Needs You** notifies you (desktop, ntfy, Telegram) when a task is blocked on human input.

**Orchestration extras:**

| Feature | What it does |
|---|---|
| Declarative Workflows | YAML-defined phases per task kind (bug fix, hotfix, investigation, run…) |
| ACP Agents | Any Agent Client Protocol agent (e.g. Gemini CLI) can run a task |
| Automations | Issues, red CI, or schedules auto-create draft Kanban cards |
| GenAI Traces | OTLP spans per provider, viewable in Jaeger/Langfuse/Phoenix |
| OS Sandbox | Agent commands confined via bubblewrap/Seatbelt |

**Safety nets.** An **OS Sandbox** (bubblewrap on Linux, Seatbelt on macOS) confines agent commands, hides credentials, and filters network access; **MCP 2026** support lets long-running verification tools (device checks, perf traces) report back as cancellable, pollable tasks instead of blocking calls.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Contributing](Contributing)
