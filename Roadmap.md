# Roadmap

> 🌍 **English translation is auto-generated on release.** See the [French version](Roadmap.fr) for the current complete page.

Upcoming features, in-flight work, and the long-term vision.

<!-- AUTOGEN:NARRATIVE:START -->
## Roadmap

WorkPilot AI ships an AI-assisted Roadmap view for feature planning, combining competitor analysis, audience targeting, and prioritized, phased rollout planning. It sits alongside the other interface views (Kanban Board, Agent Terminals, Mission Control) as one of the application's core screens.

Consistent with the project's working principle, roadmap prioritization is explicitly about **ordering by priority, never by time estimate** — WorkPilot does not produce duration forecasts for planned work. This keeps the Roadmap view aligned with how the rest of the pipeline operates: tasks and features are sequenced by what matters most, not by predicted effort or delivery dates.

| Aspect | Behavior |
|---|---|
| Analysis | Competitor analysis and audience targeting inform feature suggestions |
| Prioritization | Ranked by priority — no time/duration estimates |
| Rollout | Phased planning, feeding into the Kanban pipeline for execution |
| Downstream | Roadmap items become cards that flow through the Planner → Coder → QA Reviewer → QA Fixer pipeline |

The Roadmap view is part of WorkPilot's broader Developer Productivity toolset, which also includes the Changelog (auto-generated release notes from completed tasks) and Guided Onboarding. Like every view in the application, Roadmap's status is tracked against design documentation and automated coverage: a view without both is marked "Experimental" in the sidebar, and only verified views lose that badge — keeping the roadmap feature's maturity visible to users rather than assumed.

For teams exploring what to build next, the Roadmap view is intended as the entry point that feeds directly into the autonomous pipeline: a planned feature can move from roadmap item to an executable Kanban card without leaving the app, keeping planning and execution in the same tool rather than split across a separate product-management system.
<!-- AUTOGEN:NARRATIVE:END -->

## Recent releases

### v1.3.1 — current stable (October 28, 2026)

- **PR follow-through**: the card keeps driving its PR to merge (red checks and review threads go to the QA fixer; the merge stays human)
- **Goal mode**: a command and its exit code decide when a task is done
- **Needs you**: desktop, ntfy or Telegram notice when a task waits; approve a plan from Telegram
- **OpenTelemetry GenAI traces** for every provider
- **Best-of-N**: one task built 2 to 4 ways, ranked on numbers, you keep one
- **Automations**: a labelled issue, a red CI or a schedule creates a draft card
- **ACP agents**, Gemini CLI first
- **OS sandbox** (bubblewrap, Seatbelt) around agent commands
- **MCP 2026-07-28**: tasks and MCP Apps in the task panel
- **Repo bench**: finished cards replayed by every engine, judged by hidden tests
- **Windows apps** (WPF, WinForms, WinUI) verified through UI Automation
- **Honest effort**: each provider gets the effort on its own scale, and the picker shows what is sent
- Hardening lots M1 to M10 (no command built from the UI, no stored secret in the renderer, checked IPC boundary, CI that builds what ships, dead code removed)
- ⚠️ **Breaking**: the Continuous AI daemon is removed; automations replace it

### v1.3.0 — October 20, 2026

pi (pi.dev) as harness and provider; invisible provenance characters stripped from every file an agent writes; CI names the failing test.

Full notes: [CHANGELOG](https://github.com/krovomi/WorkPilot-AI/blob/main/CHANGELOG.md).

---

➡️ Continue: [FAQ](FAQ)
