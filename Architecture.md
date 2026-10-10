# Architecture

> 🌍 **English narrative is auto-generated on release.** See the [French version](Architecture.fr) for the current full content.

High-level map of the WorkPilot AI codebase: Electron frontend, Python backend, IPC bridges, and agent orchestration.

<!-- AUTOGEN:MODULES:START -->
| Module | Path |
|--------|------|
| `backend/accessibility_agent` | [apps/backend/accessibility_agent](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/accessibility_agent) |
| `backend/adversarial_qa` | [apps/backend/adversarial_qa](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/adversarial_qa) |
| `backend/agent_coach` | [apps/backend/agent_coach](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/agent_coach) |
| `backend/agent_endpoints` | [apps/backend/agent_endpoints](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/agent_endpoints) |
| `backend/agent_health` | [apps/backend/agent_health](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/agent_health) |
| `backend/agents` | [apps/backend/agents](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/agents) |
| `backend/analysis` | [apps/backend/analysis](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/analysis) |
| `backend/analytics` | [apps/backend/analytics](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/analytics) |
| `backend/api` | [apps/backend/api](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/api) |
| `backend/api_watcher` | [apps/backend/api_watcher](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/api_watcher) |
| `backend/architecture` | [apps/backend/architecture](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/architecture) |
| `backend/architecture_drift` | [apps/backend/architecture_drift](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/architecture_drift) |
| `backend/architecture_visualizer` | [apps/backend/architecture_visualizer](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/architecture_visualizer) |
| `backend/audit_trail` | [apps/backend/audit_trail](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/audit_trail) |
| `backend/bounty_board` | [apps/backend/bounty_board](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/bounty_board) |
| `backend/brain` | [apps/backend/brain](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/brain) |
| `backend/browser_agent` | [apps/backend/browser_agent](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/browser_agent) |
| `backend/carbon_profiler` | [apps/backend/carbon_profiler](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/carbon_profiler) |
| `backend/cicd_anomaly` | [apps/backend/cicd_anomaly](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/cicd_anomaly) |
| `backend/cli` | [apps/backend/cli](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/cli) |
| `backend/code_playground` | [apps/backend/code_playground](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/code_playground) |
| `backend/cognitive_context` | [apps/backend/cognitive_context](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/cognitive_context) |
| `backend/compliance_collector` | [apps/backend/compliance_collector](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/compliance_collector) |
| `backend/consensus_arbiter` | [apps/backend/consensus_arbiter](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/consensus_arbiter) |
| `backend/context` | [apps/backend/context](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/context) |
| `backend/context_mesh` | [apps/backend/context_mesh](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/context_mesh) |
| `backend/continuous_ai` | [apps/backend/continuous_ai](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/continuous_ai) |
| `backend/core` | [apps/backend/core](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/core) |
| `backend/cost_intelligence` | [apps/backend/cost_intelligence](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/cost_intelligence) |
| `backend/dashboard` | [apps/backend/dashboard](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/dashboard) |
| `backend/database_agent` | [apps/backend/database_agent](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/database_agent) |
| `backend/design_to_code` | [apps/backend/design_to_code](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/design_to_code) |
| `backend/doc_drift_detector` | [apps/backend/doc_drift_detector](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/doc_drift_detector) |
| `backend/docintel` | [apps/backend/docintel](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/docintel) |
| `backend/documentation` | [apps/backend/documentation](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/documentation) |
| `backend/domain_agents` | [apps/backend/domain_agents](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/domain_agents) |
| `backend/environment` | [apps/backend/environment](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/environment) |
| `backend/event_hooks` | [apps/backend/event_hooks](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/event_hooks) |
| `backend/flaky_test_detective` | [apps/backend/flaky_test_detective](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/flaky_test_detective) |
| `backend/generational_tests` | [apps/backend/generational_tests](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/generational_tests) |
| `backend/git_surgeon` | [apps/backend/git_surgeon](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/git_surgeon) |
| `backend/hermes` | [apps/backend/hermes](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/hermes) |
| `backend/hooks` | [apps/backend/hooks](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/hooks) |
| `backend/i18n_agent` | [apps/backend/i18n_agent](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/i18n_agent) |
| `backend/i18n_scaler` | [apps/backend/i18n_scaler](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/i18n_scaler) |
| `backend/ideation` | [apps/backend/ideation](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/ideation) |
| `backend/implementation_plan` | [apps/backend/implementation_plan](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/implementation_plan) |
| `backend/injection_guard` | [apps/backend/injection_guard](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/injection_guard) |
| `backend/integrations` | [apps/backend/integrations](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/integrations) |
| `backend/intent` | [apps/backend/intent](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/intent) |
| `backend/learning` | [apps/backend/learning](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/learning) |
| `backend/learning_loop` | [apps/backend/learning_loop](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/learning_loop) |
| `backend/libdocs` | [apps/backend/libdocs](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/libdocs) |
| `backend/license_governance` | [apps/backend/license_governance](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/license_governance) |
| `backend/live_companion` | [apps/backend/live_companion](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/live_companion) |
| `backend/longevity` | [apps/backend/longevity](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/longevity) |
| `backend/mem_search` | [apps/backend/mem_search](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/mem_search) |
| `backend/memory` | [apps/backend/memory](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/memory) |
| `backend/merge` | [apps/backend/merge](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/merge) |
| `backend/migration` | [apps/backend/migration](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/migration) |
| `backend/mission_control` | [apps/backend/mission_control](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/mission_control) |
| `backend/mobile` | [apps/backend/mobile](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/mobile) |
| `backend/model_router` | [apps/backend/model_router](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/model_router) |
| `backend/notebook_agent` | [apps/backend/notebook_agent](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/notebook_agent) |
| `backend/onboarding_agent` | [apps/backend/onboarding_agent](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/onboarding_agent) |
| `backend/orchestration` | [apps/backend/orchestration](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/orchestration) |
| `backend/pair_realtime` | [apps/backend/pair_realtime](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/pair_realtime) |
| `backend/parallel_variations` | [apps/backend/parallel_variations](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/parallel_variations) |
| `backend/performance` | [apps/backend/performance](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/performance) |
| `backend/planner_lib` | [apps/backend/planner_lib](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/planner_lib) |
| `backend/prediction` | [apps/backend/prediction](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prediction) |
| `backend/progress_indicator` | [apps/backend/progress_indicator](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/progress_indicator) |
| `backend/project` | [apps/backend/project](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/project) |
| `backend/prompts` | [apps/backend/prompts](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts) |
| `backend/prompts_pkg` | [apps/backend/prompts_pkg](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts_pkg) |
| `backend/qa` | [apps/backend/qa](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/qa) |
| `backend/qa_promotion` | [apps/backend/qa_promotion](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/qa_promotion) |
| `backend/regression_guardian` | [apps/backend/regression_guardian](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/regression_guardian) |
| `backend/release_coordinator` | [apps/backend/release_coordinator](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/release_coordinator) |
| `backend/replay` | [apps/backend/replay](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/replay) |
| `backend/restart_planner` | [apps/backend/restart_planner](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/restart_planner) |
| `backend/review` | [apps/backend/review](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/review) |
| `backend/rtk` | [apps/backend/rtk](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/rtk) |
| `backend/runners` | [apps/backend/runners](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/runners) |
| `backend/sandbox` | [apps/backend/sandbox](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/sandbox) |
| `backend/scheduling` | [apps/backend/scheduling](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/scheduling) |
| `backend/scripts` | [apps/backend/scripts](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/scripts) |
| `backend/security` | [apps/backend/security](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/security) |
| `backend/self_healing` | [apps/backend/self_healing](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/self_healing) |
| `backend/server` | [apps/backend/server](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/server) |
| `backend/services` | [apps/backend/services](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/services) |
| `backend/skills` | [apps/backend/skills](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/skills) |
| `backend/skills_registry` | [apps/backend/skills_registry](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/skills_registry) |
| `backend/slash_commands` | [apps/backend/slash_commands](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/slash_commands) |
| `backend/spec` | [apps/backend/spec](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/spec) |
| `backend/spec_refinement` | [apps/backend/spec_refinement](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/spec_refinement) |
| `backend/src` | [apps/backend/src](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/src) |
| `backend/streaming` | [apps/backend/streaming](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/streaming) |
| `backend/system_status` | [apps/backend/system_status](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/system_status) |
| `backend/task_logger` | [apps/backend/task_logger](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/task_logger) |
| `backend/teams` | [apps/backend/teams](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/teams) |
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
<!-- AUTOGEN:MODULES:END -->

<!-- AUTOGEN:NARRATIVE:START -->
## Architecture

WorkPilot AI runs as a desktop application combining a Python backend with an Electron/React frontend, orchestrating an autonomous multi-agent pipeline: **Planner → Coder → QA Reviewer → QA Fixer**, followed by human review and merge. Every task executes inside an isolated git worktree, so the main branch is never touched directly; changes are reintegrated through an AI-powered semantic merge that resolves conflicts intent-aware rather than line-by-line.

### Backend (`apps/backend/`)

The backend is Python and owns all agent logic. It has grown into 90+ specialized modules, with the core ones being:

| Area | Responsibility |
|---|---|
| `core/` | LLM client factory (`client.py`, the only sanctioned entry point via the Claude Agent SDK), auth, worktree isolation, platform abstraction |
| `agents/` | Planner and coder execution logic, session management |
| `qa/` | Reviewer, fixer, and the QA validation loop |
| `spec/` | Spec creation pipeline (complexity assessment → specification) |
| `runners/` | ~66 standalone entry points (spec, GitHub, Azure DevOps, self-healing, etc.) |
| `merge/` | Intent-aware semantic merge |
| `integrations/` | Graphiti memory, GitHub/GitLab, Linear, Windsurf |
| `prompts/` | 60+ system prompts, one per specialized agent |

A declarative **workflow engine** (`workflows/`) resolves a build's phases against the user's chosen effort level, the provider's capabilities, and the files touched, printing the resolved profile before the build starts.

### Frontend (`apps/frontend/`)

An Electron application with a React 19 + TypeScript renderer. The **main process** manages agent queues, Claude profile credentials, PTY-based terminals, and 100+ domain-organized IPC handlers; the **renderer** holds the Kanban board, terminals, and settings UI backed by ~96 Zustand stores; a **preload** layer bridges the two via a safe `electronAPI`.

### Execution Flow

Task creation → spec generation → planning → parallel-capable coding → QA validation → issue resolution → merge. State is tracked across dedicated stores (project, task/spec, terminal, agent, settings), giving real-time visibility into each phase.

### Security & Isolation

A three-layer model governs agent actions: OS-level sandboxing of Bash commands, filesystem restrictions to the project directory, and a dynamic command allowlist derived from the detected project stack. Credentials use OS-native secure storage (Keychain / Credential Manager) with automatic OAuth token rotation.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [CLI usage](CLI-Usage)
