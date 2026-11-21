# Specialized agents

> 🌍 **English narrative is auto-generated on release.** See the [French version](Specialized-Agents.fr) for the current full descriptions.

Beyond the main pipeline (Planner / Coder / QA), WorkPilot AI ships a library of **specialized agents** invokable from the Kanban, command palette, or CLI. The list below is regenerated automatically from `apps/backend/prompts/`.

<!-- AUTOGEN:AGENTS:START -->
| Agent | Prompt file | Category |
|-------|-------------|----------|
| `architecture_map_delta` | [apps/backend/prompts/architecture_map_delta.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/architecture_map_delta.md) | Other |
| `architecture_map_repair` | [apps/backend/prompts/architecture_map_repair.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/architecture_map_repair.md) | Other |
| `architecture_reviewer` | [apps/backend/prompts/architecture_reviewer.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/architecture_reviewer.md) | Analysis |
| `architecture_visualizer` | [apps/backend/prompts/architecture_visualizer.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/architecture_visualizer.md) | Analysis |
| `competitor_analysis` | [apps/backend/prompts/competitor_analysis.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/competitor_analysis.md) | Roadmap |
| `complexity_assessor` | [apps/backend/prompts/complexity_assessor.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/complexity_assessor.md) | Pipeline |
| `design_to_code_iteration` | [apps/backend/prompts/design_to_code_iteration.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/design_to_code_iteration.md) | Other |
| `design_to_code_pass_fix` | [apps/backend/prompts/design_to_code_pass_fix.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/design_to_code_pass_fix.md) | Other |
| `followup_planner` | [apps/backend/prompts/followup_planner.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/followup_planner.md) | Followup |
| `ideation_code_improvements` | [apps/backend/prompts/ideation_code_improvements.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/ideation_code_improvements.md) | Ideation |
| `ideation_code_quality` | [apps/backend/prompts/ideation_code_quality.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/ideation_code_quality.md) | Ideation |
| `ideation_documentation` | [apps/backend/prompts/ideation_documentation.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/ideation_documentation.md) | Ideation |
| `ideation_performance` | [apps/backend/prompts/ideation_performance.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/ideation_performance.md) | Ideation |
| `ideation_security` | [apps/backend/prompts/ideation_security.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/ideation_security.md) | Ideation |
| `ideation_ui_ux` | [apps/backend/prompts/ideation_ui_ux.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/ideation_ui_ux.md) | Ideation |
| `incident_cicd_analyzer` | [apps/backend/prompts/incident_cicd_analyzer.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/incident_cicd_analyzer.md) | Self-Healing |
| `incident_proactive_analyzer` | [apps/backend/prompts/incident_proactive_analyzer.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/incident_proactive_analyzer.md) | Self-Healing |
| `incident_production_responder` | [apps/backend/prompts/incident_production_responder.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/incident_production_responder.md) | Self-Healing |
| `insight_extractor` | [apps/backend/prompts/insight_extractor.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/insight_extractor.md) | Analysis |
| `learning_analyzer` | [apps/backend/prompts/learning_analyzer.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/learning_analyzer.md) | Analysis |
| `planner` | [apps/backend/prompts/planner.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/planner.md) | Pipeline |
| `qa_fixer` | [apps/backend/prompts/qa_fixer.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/qa_fixer.md) | Pipeline |
| `qa_reviewer` | [apps/backend/prompts/qa_reviewer.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/qa_reviewer.md) | Pipeline |
| `qa_reviewer_light` | [apps/backend/prompts/qa_reviewer_light.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/qa_reviewer_light.md) | Other |
| `qa_reviewer_targeted` | [apps/backend/prompts/qa_reviewer_targeted.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/qa_reviewer_targeted.md) | Other |
| `red_team` | [apps/backend/prompts/red_team.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/red_team.md) | Other |
| `roadmap_discovery` | [apps/backend/prompts/roadmap_discovery.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/roadmap_discovery.md) | Roadmap |
| `roadmap_features` | [apps/backend/prompts/roadmap_features.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/roadmap_features.md) | Roadmap |
| `spec_critic` | [apps/backend/prompts/spec_critic.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/spec_critic.md) | Other |
| `spec_quick` | [apps/backend/prompts/spec_quick.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/spec_quick.md) | Other |
| `spec_researcher` | [apps/backend/prompts/spec_researcher.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/spec_researcher.md) | Other |
| `spec_writer` | [apps/backend/prompts/spec_writer.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/spec_writer.md) | Other |
| `validation_fixer` | [apps/backend/prompts/validation_fixer.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/validation_fixer.md) | Other |
| `issue_triager` | [apps/backend/prompts/github/issue_triager.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/github/issue_triager.md) | GitHub |
| `pr_ai_triage` | [apps/backend/prompts/github/pr_ai_triage.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/github/pr_ai_triage.md) | GitHub |
| `pr_codebase_fit_agent` | [apps/backend/prompts/github/pr_codebase_fit_agent.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/github/pr_codebase_fit_agent.md) | GitHub |
| `pr_finding_validator` | [apps/backend/prompts/github/pr_finding_validator.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/github/pr_finding_validator.md) | GitHub |
| `pr_followup` | [apps/backend/prompts/github/pr_followup.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/github/pr_followup.md) | GitHub |
| `pr_followup_comment_agent` | [apps/backend/prompts/github/pr_followup_comment_agent.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/github/pr_followup_comment_agent.md) | GitHub |
| `pr_followup_newcode_agent` | [apps/backend/prompts/github/pr_followup_newcode_agent.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/github/pr_followup_newcode_agent.md) | GitHub |
| `pr_followup_orchestrator` | [apps/backend/prompts/github/pr_followup_orchestrator.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/github/pr_followup_orchestrator.md) | GitHub |
| `pr_followup_resolution_agent` | [apps/backend/prompts/github/pr_followup_resolution_agent.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/github/pr_followup_resolution_agent.md) | GitHub |
| `pr_logic_agent` | [apps/backend/prompts/github/pr_logic_agent.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/github/pr_logic_agent.md) | GitHub |
| `pr_parallel_orchestrator` | [apps/backend/prompts/github/pr_parallel_orchestrator.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/github/pr_parallel_orchestrator.md) | GitHub |
| `pr_quality_agent` | [apps/backend/prompts/github/pr_quality_agent.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/github/pr_quality_agent.md) | GitHub |
| `pr_reviewer` | [apps/backend/prompts/github/pr_reviewer.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/github/pr_reviewer.md) | GitHub |
| `pr_security_agent` | [apps/backend/prompts/github/pr_security_agent.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/github/pr_security_agent.md) | GitHub |
| `pr_structural` | [apps/backend/prompts/github/pr_structural.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/github/pr_structural.md) | GitHub |
| `pr_template_filler` | [apps/backend/prompts/github/pr_template_filler.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/github/pr_template_filler.md) | GitHub |

_Auto-generated from `apps/backend/prompts/` · 49 agents._
<!-- AUTOGEN:AGENTS:END -->

<!-- AUTOGEN:NARRATIVE:START -->
## Specialized Agents

Beyond the core pipeline (spec → planner → coder → QA reviewer → QA fixer), WorkPilot AI runs a set of specialized agents that handle narrower, well-defined jobs. Each one writes its output to a review branch rather than directly into your project folder, so nothing reaches your repository without passing through a pull request you review.

| Agent | What it does |
|---|---|
| Test generator | Finds coverage gaps and writes unit, E2E, or TDD tests in the framework matching the file's own stack |
| Flaky test detective | Diagnoses unstable tests, reports the likely cause, and proposes a fix card |
| Refactorer | Suggests and applies refactoring improvements |
| Docs and drift | Flags stale documentation and outdated code examples across languages |
| Accessibility agent | Scores pages against WCAG 2.2 and proposes fixes |
| i18n agent | Manages translation keys, orphaned strings, pluralization, and RTL concerns |
| API contract watcher | Compares OpenAPI/GraphQL/protobuf definitions against the base branch to catch breaking changes |
| Compliance evidence | Gathers dated evidence (tasks, git history, configuration) against compliance controls |
| Notebook agent | Understands cell dependencies in notebooks and runs them in a fresh kernel |
| Migration guard | Assesses what a task's database migrations would do in production |
| Self-healing | Reacts to CI failures and attempts fixes |
| Technical debt tracker | Tracks and surfaces technical debt across the codebase |

Two related capabilities sit alongside these agents:

- **Release Train** deploys your services in dependency order, running health and smoke checks between stages, with a manual click required per production service.
- **Git history surgeon** rewrites a branch's commit history (fix-ups, convention, splitting) onto a new branch with identical resulting code, without ever pushing on its own.

A **personal coach** agent complements this set by learning your coding style per language from git history and lint configuration, then feeding your preferences into the coder and QA fixer prompts. All of these agents read and write to the same **shared memory** (an Obsidian vault and graph), so lessons learned in one session carry over across providers and future builds.
<!-- AUTOGEN:NARRATIVE:END -->

---

## REA: what a shipped build exposes

[REA](https://github.com/morluto/rea) (npm `rea-agents`) reads a build without running it. WorkPilot pins one version (installed in one click from **CLI Tools**) and runs only its static readers, without a shell or your credentials.

- **Artifact exposure gate** — after QA, REA reads the build output the task left (Electron or Tauri bundle, APK, web build and its source maps, .NET `publish` folder, jar, wheel, Rust binary…) and reports what it exposes. It warns by default; in `strict`, or when the workflow declares the hard gate `artifact-exposure`, an exposed check at the threshold sends the task back to the fixer. The Release Train runs the same `exposure` step before deploying each service.
- **Public .NET API kept during a migration** — after QA on a .NET task, each library it touches is built before and after the task in throwaway copies and REA compares the two assemblies: a public member removed, made internal, renamed or with a changed signature is reported. It blocks during a .NET migration prepared by WorkPilot, or when the workflow declares `public-api-stable`.
- What REA could not decide never blocks, and a check that could not run never counts as passed. Design: [rea.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/rea.md).

## WinDev, WebDev and WinDev Mobile

A project saved in text format (Git option, version 25 and later) gets the `wlangage` and `windev-text-format` skills, and every Kanban agent knows it edits only WLangage code, never the properties only the editor writes nor binary files; what only the editor can do becomes a « To do in the WinDev editor » step. A QA gate compares each changed WinDev file with its version before the task and sends back anything only the editor may write (a binary changed, an invented control or element, a duplicated `procedure_id`, a file that no longer reads). WLangage is coloured in the diff viewer and can be translated to other languages; a project in native format is reported instead of guessed, and compiling and testing stay in WinDev. Design: [windev.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/windev.md).

---

➡️ Continue: [Integrations](Integrations)
