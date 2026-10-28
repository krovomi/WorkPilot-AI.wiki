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

_Auto-generated from `apps/backend/prompts/` · 44 agents._
<!-- AUTOGEN:AGENTS:END -->

<!-- AUTOGEN:NARRATIVE:START -->
## Specialized Agents

WorkPilot AI's pipeline runs on a roster of specialized agents, each scoped to a distinct part of the build lifecycle. The core pipeline — **Planner → Coder → QA Reviewer → QA Fixer** — handles complexity assessment, parallel implementation, acceptance-criteria validation, and automated fix loops, with human review and merge closing out the flow. Beyond this core, dedicated agents cover test generation (with live streaming of code as it's written), flaky-test detection from JUnit/TRX reports, safe refactoring, documentation generation, framework migrations, and release coordination. A **Memory Manager** agent maintains the shared brain — one Obsidian vault read and written by every agent across sessions.

| Agent | Role |
|-------|------|
| Planner | Complexity assessment, phased subtask breakdown, dependency analysis |
| Coder | Context-aware implementation with parallel subagent spawning |
| QA Reviewer / Fixer | Acceptance criteria validation and automated issue resolution |
| Test Generator | Unit and integration test generation with live streaming |
| Flaky Test Detective | Surfaces intermittently failing tests from test reports |
| Refactorer | Safe code refactoring with pattern detection and API migration |
| Documenter | README, API docs, and architecture documentation generation |
| Migration Agent | Framework and library migration with breaking change detection |
| Release Coordinator | Release readiness, changelog, and version bumps |
| Memory Manager | The shared brain, read and written across sessions |

Rather than being declared individually by each agent, **subagents** live in a single registry (`apps/backend/agents/subagents/`), and each session is assembled from phase defaults (e.g. the coder gets `code-reviewer`, `test-runner`, `architecture-analyst`), language-specific overlays (.NET, Python, TypeScript, Java, Go, Rust inject their own test commands), and a mobile overlay adding device and store-readiness checks — capped at 7 subagents per session. Every agent type only uses the tools it declares — enforced across every provider, not just Claude — and this roster reaches the model differently depending on the provider: natively via Claude's SDK, emulated through a `delegate` tool and child session on other providers, or not at all for CLI-based providers that bring their own tools. Output from a subagent is always treated as untrusted, bounded data.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Integrations](Integrations)
