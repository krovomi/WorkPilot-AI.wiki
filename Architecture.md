# Architecture

> 🌍 **English narrative is auto-generated on release.** See the [French version](Architecture.fr) for the current full content.

High-level map of the WorkPilot AI codebase: Electron frontend, Python backend, IPC bridges, and agent orchestration.

<!-- AUTOGEN:MODULES:START -->
| Module | Path |
|--------|------|
| `backend/accessibility_agent` | [apps/backend/accessibility_agent](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/accessibility_agent) |
| `backend/agent_coach` | [apps/backend/agent_coach](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/agent_coach) |
| `backend/agent_endpoints` | [apps/backend/agent_endpoints](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/agent_endpoints) |
| `backend/agent_health` | [apps/backend/agent_health](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/agent_health) |
| `backend/agent_runtime` | [apps/backend/agent_runtime](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/agent_runtime) |
| `backend/agent_trace` | [apps/backend/agent_trace](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/agent_trace) |
| `backend/agents` | [apps/backend/agents](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/agents) |
| `backend/analysis` | [apps/backend/analysis](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/analysis) |
| `backend/analytics` | [apps/backend/analytics](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/analytics) |
| `backend/api_watcher` | [apps/backend/api_watcher](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/api_watcher) |
| `backend/architecture` | [apps/backend/architecture](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/architecture) |
| `backend/architecture_drift` | [apps/backend/architecture_drift](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/architecture_drift) |
| `backend/architecture_visualizer` | [apps/backend/architecture_visualizer](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/architecture_visualizer) |
| `backend/audit_trail` | [apps/backend/audit_trail](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/audit_trail) |
| `backend/bench` | [apps/backend/bench](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/bench) |
| `backend/best_of_n` | [apps/backend/best_of_n](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/best_of_n) |
| `backend/board_mcp` | [apps/backend/board_mcp](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/board_mcp) |
| `backend/bounty_board` | [apps/backend/bounty_board](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/bounty_board) |
| `backend/brain` | [apps/backend/brain](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/brain) |
| `backend/browser_agent` | [apps/backend/browser_agent](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/browser_agent) |
| `backend/carbon_profiler` | [apps/backend/carbon_profiler](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/carbon_profiler) |
| `backend/changelog_generator` | [apps/backend/changelog_generator](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/changelog_generator) |
| `backend/cicd_anomaly` | [apps/backend/cicd_anomaly](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/cicd_anomaly) |
| `backend/cli` | [apps/backend/cli](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/cli) |
| `backend/code_playground` | [apps/backend/code_playground](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/code_playground) |
| `backend/cognitive_context` | [apps/backend/cognitive_context](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/cognitive_context) |
| `backend/compliance_collector` | [apps/backend/compliance_collector](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/compliance_collector) |
| `backend/consensus_arbiter` | [apps/backend/consensus_arbiter](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/consensus_arbiter) |
| `backend/context` | [apps/backend/context](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/context) |
| `backend/context_mesh` | [apps/backend/context_mesh](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/context_mesh) |
| `backend/context_mgmt` | [apps/backend/context_mgmt](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/context_mgmt) |
| `backend/core` | [apps/backend/core](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/core) |
| `backend/cost_intelligence` | [apps/backend/cost_intelligence](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/cost_intelligence) |
| `backend/cross_review` | [apps/backend/cross_review](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/cross_review) |
| `backend/dashboard` | [apps/backend/dashboard](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/dashboard) |
| `backend/dependency_guard` | [apps/backend/dependency_guard](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/dependency_guard) |
| `backend/doc_drift_detector` | [apps/backend/doc_drift_detector](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/doc_drift_detector) |
| `backend/doc_languages` | [apps/backend/doc_languages](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/doc_languages) |
| `backend/docintel` | [apps/backend/docintel](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/docintel) |
| `backend/domain_agents` | [apps/backend/domain_agents](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/domain_agents) |
| `backend/dotnet_upgrade` | [apps/backend/dotnet_upgrade](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/dotnet_upgrade) |
| `backend/environment` | [apps/backend/environment](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/environment) |
| `backend/event_hooks` | [apps/backend/event_hooks](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/event_hooks) |
| `backend/flaky_test_detective` | [apps/backend/flaky_test_detective](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/flaky_test_detective) |
| `backend/foundation` | [apps/backend/foundation](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/foundation) |
| `backend/genai_trace` | [apps/backend/genai_trace](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/genai_trace) |
| `backend/generational_tests` | [apps/backend/generational_tests](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/generational_tests) |
| `backend/git_surgeon` | [apps/backend/git_surgeon](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/git_surgeon) |
| `backend/goal` | [apps/backend/goal](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/goal) |
| `backend/harness` | [apps/backend/harness](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/harness) |
| `backend/hermes` | [apps/backend/hermes](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/hermes) |
| `backend/hooks` | [apps/backend/hooks](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/hooks) |
| `backend/i18n_agent` | [apps/backend/i18n_agent](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/i18n_agent) |
| `backend/i18n_scaler` | [apps/backend/i18n_scaler](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/i18n_scaler) |
| `backend/ideation` | [apps/backend/ideation](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/ideation) |
| `backend/implementation_plan` | [apps/backend/implementation_plan](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/implementation_plan) |
| `backend/injection_guard` | [apps/backend/injection_guard](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/injection_guard) |
| `backend/integrations` | [apps/backend/integrations](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/integrations) |
| `backend/learning` | [apps/backend/learning](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/learning) |
| `backend/learning_loop` | [apps/backend/learning_loop](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/learning_loop) |
| `backend/libdocs` | [apps/backend/libdocs](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/libdocs) |
| `backend/license_governance` | [apps/backend/license_governance](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/license_governance) |
| `backend/live_companion` | [apps/backend/live_companion](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/live_companion) |
| `backend/longevity` | [apps/backend/longevity](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/longevity) |
| `backend/mcp_pins` | [apps/backend/mcp_pins](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/mcp_pins) |
| `backend/mcp_tasks` | [apps/backend/mcp_tasks](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/mcp_tasks) |
| `backend/mem_search` | [apps/backend/mem_search](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/mem_search) |
| `backend/memory` | [apps/backend/memory](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/memory) |
| `backend/merge` | [apps/backend/merge](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/merge) |
| `backend/migration` | [apps/backend/migration](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/migration) |
| `backend/mission_control` | [apps/backend/mission_control](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/mission_control) |
| `backend/mobile` | [apps/backend/mobile](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/mobile) |
| `backend/model_router` | [apps/backend/model_router](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/model_router) |
| `backend/mutation_gate` | [apps/backend/mutation_gate](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/mutation_gate) |
| `backend/notebook_agent` | [apps/backend/notebook_agent](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/notebook_agent) |
| `backend/offline_policy` | [apps/backend/offline_policy](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/offline_policy) |
| `backend/onboarding_agent` | [apps/backend/onboarding_agent](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/onboarding_agent) |
| `backend/orchestration` | [apps/backend/orchestration](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/orchestration) |
| `backend/os_sandbox` | [apps/backend/os_sandbox](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/os_sandbox) |
| `backend/pair_realtime` | [apps/backend/pair_realtime](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/pair_realtime) |
| `backend/performance` | [apps/backend/performance](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/performance) |
| `backend/pr_followup` | [apps/backend/pr_followup](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/pr_followup) |
| `backend/progress_indicator` | [apps/backend/progress_indicator](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/progress_indicator) |
| `backend/project` | [apps/backend/project](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/project) |
| `backend/prompts` | [apps/backend/prompts](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts) |
| `backend/prompts_pkg` | [apps/backend/prompts_pkg](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts_pkg) |
| `backend/provenance` | [apps/backend/provenance](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/provenance) |
| `backend/qa` | [apps/backend/qa](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/qa) |
| `backend/qa_promotion` | [apps/backend/qa_promotion](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/qa_promotion) |
| `backend/regression_guardian` | [apps/backend/regression_guardian](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/regression_guardian) |
| `backend/release_coordinator` | [apps/backend/release_coordinator](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/release_coordinator) |
| `backend/replay` | [apps/backend/replay](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/replay) |
| `backend/requirement_trace` | [apps/backend/requirement_trace](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/requirement_trace) |
| `backend/restart_planner` | [apps/backend/restart_planner](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/restart_planner) |
| `backend/review` | [apps/backend/review](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/review) |
| `backend/rtk` | [apps/backend/rtk](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/rtk) |
| `backend/runners` | [apps/backend/runners](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/runners) |
| `backend/scheduling` | [apps/backend/scheduling](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/scheduling) |
| `backend/scripts` | [apps/backend/scripts](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/scripts) |
| `backend/security` | [apps/backend/security](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/security) |
| `backend/self_healing` | [apps/backend/self_healing](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/self_healing) |
| `backend/server` | [apps/backend/server](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/server) |
| `backend/services` | [apps/backend/services](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/services) |
| `backend/shared_board` | [apps/backend/shared_board](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/shared_board) |
| `backend/shared_features` | [apps/backend/shared_features](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/shared_features) |
| `backend/skills_registry` | [apps/backend/skills_registry](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/skills_registry) |
| `backend/slash_commands` | [apps/backend/slash_commands](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/slash_commands) |
| `backend/spec` | [apps/backend/spec](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/spec) |
| `backend/streaming` | [apps/backend/streaming](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/streaming) |
| `backend/subagents` | [apps/backend/subagents](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/subagents) |
| `backend/system_status` | [apps/backend/system_status](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/system_status) |
| `backend/task_logger` | [apps/backend/task_logger](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/task_logger) |
| `backend/task_split` | [apps/backend/task_split](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/task_split) |
| `backend/tasks` | [apps/backend/tasks](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/tasks) |
| `backend/tech_debt` | [apps/backend/tech_debt](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/tech_debt) |
| `backend/test_generation` | [apps/backend/test_generation](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/test_generation) |
| `backend/timeline` | [apps/backend/timeline](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/timeline) |
| `backend/ui` | [apps/backend/ui](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/ui) |
| `backend/uiux` | [apps/backend/uiux](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/uiux) |
| `backend/vendor` | [apps/backend/vendor](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/vendor) |
| `backend/verify` | [apps/backend/verify](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/verify) |
| `backend/virtual_reviewer` | [apps/backend/virtual_reviewer](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/virtual_reviewer) |
| `backend/watermarks` | [apps/backend/watermarks](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/watermarks) |
| `backend/workflows` | [apps/backend/workflows](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/workflows) |
| `frontend/e2e` | [apps/frontend/e2e](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/frontend/e2e) |
| `frontend/resources` | [apps/frontend/resources](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/frontend/resources) |
| `frontend/scripts` | [apps/frontend/scripts](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/frontend/scripts) |
| `frontend/src` | [apps/frontend/src](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/frontend/src) |
| `mobile/assets` | [apps/mobile/assets](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/mobile/assets) |
| `mobile/e2e` | [apps/mobile/e2e](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/mobile/e2e) |
| `mobile/locales` | [apps/mobile/locales](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/mobile/locales) |
| `mobile/src` | [apps/mobile/src](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/mobile/src) |
<!-- AUTOGEN:MODULES:END -->

<!-- AUTOGEN:NARRATIVE:START -->
## Architecture

WorkPilot AI runs a six-stage pipeline — **spec → planner → coder → QA reviewer → QA fixer → human review → merge** — with each task isolated in its own git worktree. The task's **kind** (feature, bug fix, hotfix, investigation, run, refactoring, upgrade, test, docs, spike), classified without a model call, selects which declarative workflow (`workflows/<name>/workflow.yaml`) actually runs: a bug fix reproduces the issue first, an investigation produces a report with no code, a run is reviewed as a procedure before Python executes it behind a command allowlist.

**Specialized agents** handle each phase: Planner (complexity assessment, subtask breakdown), Coder (implementation, can spawn parallel subagents), QA Reviewer/Fixer (acceptance-criteria validation and automated fixes), plus supporting agents (Test Generator, Refactorer, Documenter, Migration Agent, Memory Manager).

| Layer | Location | Role |
|---|---|---|
| Backend | `apps/backend/` | Python agents, pipeline, FastAPI (`127.0.0.1:9000`), WebSocket (`:8765`) |
| `core/` | `apps/backend/core/` | The single LLM client factory (`create_client()` / `create_agent_client()`) |
| `foundation/` | `apps/backend/foundation/` | Lowest layer: platform, path safety, git — imports nothing else in the backend |
| Subagents | `apps/backend/subagents/` | One registry; each session gets a roster composed from phase defaults, language/mobile overlays, and caller-supplied agents (capped at 7) |
| Frontend | `apps/frontend/` | Electron + React + TypeScript, split into main / preload / renderer |

Subagents reach the model differently per provider: **native** (Claude's SDK `Agent` tool), **emulated** (a `delegate` tool spawning a child session for Copilot, OpenAI, Gemini, Ollama, Mistral, DeepSeek, Grok, Windsurf), or **none** (CLIs like Codex, OpenCode, Antigravity, pi bring their own tools).

Security follows a three-layer model: an **OS sandbox** (bubblewrap on Linux, Seatbelt on macOS) confines agent commands, **filesystem restrictions** keep writes inside the task's worktree, and a **dynamic command allowlist** only approves commands matching the detected project stack. Cross-process boundaries (renderer → main → backend → LLM → tools) are revalidated on the receiving side, never trusted from the caller.

Cross-layer links are enforced by tests that read the source itself — IPC channel parity, backend import-cycle limits (reduced from 81 to 10 units via `foundation/` and the `agent_runtime` port), and one test row per UI view.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [CLI usage](CLI-Usage)
