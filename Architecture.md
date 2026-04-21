# Architecture

> 🌍 **English narrative is auto-generated on release.** See the [French version](Architecture.fr) for the current full content.

High-level map of the WorkPilot AI codebase: Electron frontend, Python backend, IPC bridges, and agent orchestration.

<!-- AUTOGEN:MODULES:START -->
| Module | Path |
|--------|------|
| `backend/accessibility_agent` | [apps/backend/accessibility_agent](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/accessibility_agent) |
| `backend/adversarial_qa` | [apps/backend/adversarial_qa](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/adversarial_qa) |
| `backend/agent_coach` | [apps/backend/agent_coach](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/agent_coach) |
| `backend/agents` | [apps/backend/agents](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/agents) |
| `backend/analysis` | [apps/backend/analysis](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/analysis) |
| `backend/analytics` | [apps/backend/analytics](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/analytics) |
| `backend/api` | [apps/backend/api](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/api) |
| `backend/api_watcher` | [apps/backend/api_watcher](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/api_watcher) |
| `backend/architecture` | [apps/backend/architecture](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/architecture) |
| `backend/architecture_visualizer` | [apps/backend/architecture_visualizer](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/architecture_visualizer) |
| `backend/bounty_board` | [apps/backend/bounty_board](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/bounty_board) |
| `backend/browser_agent` | [apps/backend/browser_agent](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/browser_agent) |
| `backend/carbon_profiler` | [apps/backend/carbon_profiler](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/carbon_profiler) |
| `backend/cli` | [apps/backend/cli](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/cli) |
| `backend/compliance_collector` | [apps/backend/compliance_collector](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/compliance_collector) |
| `backend/consensus_arbiter` | [apps/backend/consensus_arbiter](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/consensus_arbiter) |
| `backend/context` | [apps/backend/context](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/context) |
| `backend/context_mesh` | [apps/backend/context_mesh](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/context_mesh) |
| `backend/continuous_ai` | [apps/backend/continuous_ai](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/continuous_ai) |
| `backend/core` | [apps/backend/core](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/core) |
| `backend/cost_intelligence` | [apps/backend/cost_intelligence](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/cost_intelligence) |
| `backend/database_agent` | [apps/backend/database_agent](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/database_agent) |
| `backend/design_to_code` | [apps/backend/design_to_code](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/design_to_code) |
| `backend/doc_drift_detector` | [apps/backend/doc_drift_detector](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/doc_drift_detector) |
| `backend/documentation` | [apps/backend/documentation](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/documentation) |
| `backend/environment` | [apps/backend/environment](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/environment) |
| `backend/flaky_test_detective` | [apps/backend/flaky_test_detective](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/flaky_test_detective) |
| `backend/git_surgeon` | [apps/backend/git_surgeon](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/git_surgeon) |
| `backend/i18n_agent` | [apps/backend/i18n_agent](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/i18n_agent) |
| `backend/ideation` | [apps/backend/ideation](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/ideation) |
| `backend/implementation_plan` | [apps/backend/implementation_plan](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/implementation_plan) |
| `backend/injection_guard` | [apps/backend/injection_guard](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/injection_guard) |
| `backend/integrations` | [apps/backend/integrations](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/integrations) |
| `backend/intent` | [apps/backend/intent](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/intent) |
| `backend/learning` | [apps/backend/learning](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/learning) |
| `backend/learning_loop` | [apps/backend/learning_loop](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/learning_loop) |
| `backend/live_companion` | [apps/backend/live_companion](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/live_companion) |
| `backend/memory` | [apps/backend/memory](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/memory) |
| `backend/merge` | [apps/backend/merge](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/merge) |
| `backend/migration` | [apps/backend/migration](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/migration) |
| `backend/mission_control` | [apps/backend/mission_control](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/mission_control) |
| `backend/notebook_agent` | [apps/backend/notebook_agent](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/notebook_agent) |
| `backend/onboarding_agent` | [apps/backend/onboarding_agent](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/onboarding_agent) |
| `backend/orchestration` | [apps/backend/orchestration](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/orchestration) |
| `backend/performance` | [apps/backend/performance](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/performance) |
| `backend/planner_lib` | [apps/backend/planner_lib](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/planner_lib) |
| `backend/prediction` | [apps/backend/prediction](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/prediction) |
| `backend/project` | [apps/backend/project](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/project) |
| `backend/prompts` | [apps/backend/prompts](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/prompts) |
| `backend/prompts_pkg` | [apps/backend/prompts_pkg](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/prompts_pkg) |
| `backend/qa` | [apps/backend/qa](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/qa) |
| `backend/regression_guardian` | [apps/backend/regression_guardian](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/regression_guardian) |
| `backend/release_coordinator` | [apps/backend/release_coordinator](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/release_coordinator) |
| `backend/replay` | [apps/backend/replay](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/replay) |
| `backend/review` | [apps/backend/review](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/review) |
| `backend/runners` | [apps/backend/runners](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/runners) |
| `backend/sandbox` | [apps/backend/sandbox](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/sandbox) |
| `backend/scheduling` | [apps/backend/scheduling](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/scheduling) |
| `backend/scripts` | [apps/backend/scripts](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/scripts) |
| `backend/security` | [apps/backend/security](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/security) |
| `backend/self_healing` | [apps/backend/self_healing](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/self_healing) |
| `backend/services` | [apps/backend/services](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/services) |
| `backend/skills` | [apps/backend/skills](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/skills) |
| `backend/spec` | [apps/backend/spec](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/spec) |
| `backend/spec_refinement` | [apps/backend/spec_refinement](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/spec_refinement) |
| `backend/src` | [apps/backend/src](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/src) |
| `backend/streaming` | [apps/backend/streaming](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/streaming) |
| `backend/task_logger` | [apps/backend/task_logger](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/task_logger) |
| `backend/teams` | [apps/backend/teams](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/teams) |
| `backend/tech_debt` | [apps/backend/tech_debt](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/tech_debt) |
| `backend/ui` | [apps/backend/ui](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/backend/ui) |
| `frontend/e2e` | [apps/frontend/e2e](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/frontend/e2e) |
| `frontend/resources` | [apps/frontend/resources](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/frontend/resources) |
| `frontend/scripts` | [apps/frontend/scripts](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/frontend/scripts) |
| `frontend/src` | [apps/frontend/src](https://github.com/tleub-ebp/WorkPilot-AI/blob/develop/apps/frontend/src) |
<!-- AUTOGEN:MODULES:END -->

<!-- AUTOGEN:NARRATIVE:START -->
_Architectural narrative regenerated from `docs/CLAUDE.md` and top-level module READMEs._
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [CLI usage](CLI-Usage)
