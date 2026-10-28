# Roadmap

> 🌍 **English translation is auto-generated on release.** See the [French version](Roadmap.fr) for the current complete page.

Upcoming features, in-flight work, and the long-term vision.

<!-- AUTOGEN:NARRATIVE:START -->
## Roadmap

The Roadmap view brings AI-assisted feature planning into the same desktop app that plans and builds the work it produces. Rather than maintaining a separate planning tool, WorkPilot AI generates and organizes roadmap items with competitor analysis and audience targeting baked into the planning step, and any item can flow directly into the Kanban board's planner → coder → QA pipeline once it's ready to build.

### What it does

| Capability | Description |
|---|---|
| **AI-assisted planning** | Suggests and structures features based on project context |
| **Prioritization** | Orders candidate work by priority |
| **Phased rollout** | Breaks larger initiatives into stages rather than one monolithic push |
| **Competitor analysis** | Informs feature decisions with a view of what comparable products offer |
| **Audience targeting** | Frames roadmap items against the users they're meant to serve |

### Design principle: no time estimates

Consistent with WorkPilot AI's broader rule that nothing is ordered by predicted duration, the Roadmap view orders work by priority, not by time-to-complete. There is no "two weeks" or "Q3" framing baked into the tool — planning stays grounded in what matters most to build next, not when it might be done.

### Where it fits

The Roadmap is one of the app's primary views, alongside the Kanban Board, Agent Terminals, and Mission Control. A roadmap item is a planning artifact; turning it into actual code still goes through the same multi-agent pipeline (spec → planner → coder → QA reviewer → QA fixer → human review → merge) as any other task, each running in its own isolated git worktree so roadmap-driven work never touches the main branch directly until it's reviewed and merged.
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
