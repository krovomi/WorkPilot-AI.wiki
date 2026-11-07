# Advanced features

> 🌍 **English translation is auto-generated on release.** See the [French version](Advanced-Features.fr) for the current complete page.

Mission Control, Arena Mode, Self-Healing, Voice Control, Batch Review Wizard, Multi-repo orchestration.

<!-- AUTOGEN:NARRATIVE:START -->
## Advanced Features

WorkPilot AI goes well beyond a basic plan-code-review loop, layering verification, governance, and orchestration features on top of the core pipeline.

**Verification and proof.** The `verify` phase launches the changed app itself and drives it to the state the task asked for — via Chrome DevTools for web/Electron, an emulator for mobile, OpenAPI for APIs, or Windows UI Automation for WPF/WinForms/WinUI — keeping proof rather than assuming success. Verification scenarios can be filmed and compared against the pre-task baseline to highlight what changed. **Cross Review** adds a second model/provider that reads the diff against the spec before a PR is finalized, and **Hard Gates After QA** (`deps-exist`, `tests-bite`, `proof-checks`) catch invented dependencies, weak tests, and formal-proof failures.

**Orchestration at scale.** **Best-of-N** builds a task multiple times in parallel worktrees with different providers/models and ranks the results numerically — nothing merges automatically. **Stacked Tasks** let dependent cards branch off an unmerged prerequisite and rebase/retarget automatically. **Multi-Repo Orchestration** sequences a single change across several repositories, passing context forward as each repo clears QA.

**Governance and traceability.**

| Feature | What it does |
|---|---|
| Agent Trace | Records which PR lines were AI-written, and by which model |
| Provenance Dossier | Bundles attribution, SBOM, and gate results per PR |
| Requirement Traceability | Links each spec requirement to its files and tests |
| Goal Mode | Treats a passing command, not a reviewer, as "done" |

**Human-in-the-loop controls.** **Steering** lets you redirect a running agent mid-task without pausing it. **Guided Review** presents the diff subtask-by-subtask with inline, addressable comments. **PR Follow-Through** keeps pushing fixes for red CI checks or unresolved review threads after the PR opens, never forcing or merging on its own.

**Standards and extensibility.** MCP 2026 support exposes long-running verification calls as pollable tasks and lets installed MCP servers render sandboxed views in the task panel. **Declarative Workflows** (`workflows/*/workflow.yaml`) resolve per task kind, effort level, and provider capability, with **Board over MCP** exposing the Kanban itself to external AI tools like Claude Code or Cursor.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Contributing](Contributing)
