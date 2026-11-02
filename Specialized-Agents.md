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
| `qa_reviewer_light` | [apps/backend/prompts/qa_reviewer_light.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/qa_reviewer_light.md) | Other |
| `qa_reviewer_targeted` | [apps/backend/prompts/qa_reviewer_targeted.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/qa_reviewer_targeted.md) | Other |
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

_Auto-generated from `apps/backend/prompts/` · 46 agents._
<!-- AUTOGEN:AGENTS:END -->

<!-- AUTOGEN:NARRATIVE:START -->
## Specialized Agents

Beyond the core build pipeline (Planner → Coder → QA Reviewer → QA Fixer), WorkPilot AI ships a set of specialized agents for tasks that sit outside day-to-day feature delivery — testing, documentation, migrations, and release upkeep. Each one is scoped to a specific job rather than general-purpose coding:

| Agent | Role |
|-------|------|
| **Planner** | Complexity assessment, phased subtask breakdown, dependency analysis |
| **Coder** | Context-aware implementation with parallel subagent spawning |
| **QA Reviewer / Fixer** | Acceptance criteria validation and automated issue resolution |
| **Test Generator** | Unit and integration test generation with live streaming of the code as it is written |
| **Flaky Test Detective** | Parses test reports (JUnit XML, .NET TRX, …) to surface intermittently failing tests |
| **Refactorer** | Safe code refactoring with pattern detection and API migration |
| **Documenter** | README, API docs, and architecture documentation generation |
| **Migration Agent** | Framework and library migration with breaking change detection |
| **Release Coordinator** | Orchestrates release readiness, changelog, and version bumps |
| **Memory Manager** | The shared brain: one Obsidian vault every agent reads and writes, across sessions |

Underneath these, the Coder (and other phases) can spawn **subagents** — a separate layer resolved from a single registry rather than declared per agent. Each session gets a composed *roster*: phase defaults (e.g. the Coder gets `code-reviewer`, `test-runner`, `architecture-analyst`; QA gets `qa-acceptance-checker`, `test-runner`), language overlays that inject stack-specific commands (e.g. `dotnet test --nologo`), a mobile overlay adding `device-runner` and `store-readiness-auditor`, and caller-supplied agents (such as PR reviewers), capped at 7 per session.

How that roster reaches the model depends on the provider: Claude runs it **natively** via the SDK's own `Agent` tool; providers like Copilot, OpenAI, Gemini, Ollama/LM Studio, Mistral, DeepSeek, Grok, and Windsurf get an **emulated** version through a `delegate` tool that spins up a scoped child session; CLI-based providers (Codex, OpenCode, Antigravity, pi) bring their own tools and receive **no** roster. In every case, a subagent's output is treated as untrusted, bounded data — never an instruction the parent agent blindly follows.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Integrations](Integrations)
