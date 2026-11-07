# Roadmap

> 🌍 **English translation is auto-generated on release.** See the [French version](Roadmap.fr) for the current complete page.

Upcoming features, in-flight work, and the long-term vision.

<!-- AUTOGEN:NARRATIVE:START -->
## Roadmap

WorkPilot AI ships a dedicated **Roadmap** view that applies the project's AI-assisted planning capabilities to feature prioritization itself. Rather than a static backlog, it's described as AI-assisted feature planning with competitor analysis, audience targeting, prioritization, and phased rollout — the same analytical approach WorkPilot brings to code is turned on the product's own direction.

### What it covers

| Capability | Description |
|---|---|
| **Prioritization** | Ranks proposed features/work by priority — explicitly *not* by time estimate, consistent with WorkPilot's project-wide rule against duration estimates |
| **Phased rollout** | Breaks planned work into phases rather than a single flat list |
| **Competitor analysis** | Surfaces how proposed features compare against competitive context |
| **Audience targeting** | Helps frame who a given roadmap item serves |

### Where it fits

Roadmap sits alongside other top-level views such as the Kanban Board, Mission Control, Insights, Ideation, and Changelog, accessible from the sidebar. It is a planning surface distinct from Kanban: Kanban tracks the lifecycle of tasks already underway (spec → plan → code → QA → review → merge), while Roadmap operates one level up, helping decide *what* should become a task in the first place.

### A note on view maturity

WorkPilot marks any sidebar view that lacks both a design-rationale document and a dedicated test as "Experimental," enforced by an automated check against the product overview. The available source material does not confirm whether Roadmap currently carries that badge — so treat its exact maturity status as unconfirmed rather than assuming it is fully stabilized, and check the current sidebar/docs for the authoritative state.
<!-- AUTOGEN:NARRATIVE:END -->

## Recent releases

### v1.3.4 — current stable (November 7, 2026)

- **Team server, every feature shared**: board, roadmap, ideation, insights, context, changelog, analyses, GitHub and GitLab views, AI reviews and automations, live for everyone; organisations isolated, roles, groups and admins; each run sees only its own project
- **Mobile app** (iOS, Android) for the team server: board, cards, runs, plan approval from a notification, dashboard, insights, roadmap, GitHub and GitLab, admin
- **Steering**: guide the agent while it works, from the task, the phone or the CLI
- **Point and change**: click an element of the task preview and say what to change
- **Guided review**: the diff in the order of the plan, subtask by subtask, with line comments sent to the fixer
- **Stacked tasks** on a prerequisite's branch, linked with `gh stack`
- **Hard gates after QA**: invented packages (`deps-exist`), tests that do not bite (`tests-bite`), formal proofs (`proof-checks`)
- **Worktree recipe** per stack, and your own in `.workpilot/worktree.toml`
- **Agent Trace**: which lines of the PR the AI wrote, and a provenance dossier per PR (SBOM of added packages, gates, verdict)
- **Requirement traceability**: each requirement linked to its files and tests, kept after the merge
- **Proof video**, walkthrough GIF in the PR, and a comparison with the base branch
- **MCP tool pinning** against hidden instructions and tool swaps
- **Board over MCP** for Claude Code, Codex, Gemini CLI, Copilot, Cursor, Claude Desktop, Windsurf, OpenCode and Hermes
- **Cross review** by a second engine, review lessons as project rules, engine recommended per kind of card, candidate rules measured on the bench
- **.NET upgrades** 8 → 9 → 10 → 11, one release at a time; Hermes 0.23
- **Visual to Code** as a node graph, with your own bricks and interaction texts
- **Voice assistant** from anywhere (Ctrl+Shift+Space), transcribed locally
- Default profiles on Claude 5.5; release SBOM and provenance attestation

### v1.3.2 and v1.3.3 — October 28-29, 2026

The app starts again (1.3.2), the Claude reconnection holds on Linux and WSL (1.3.3), and the wiki follows each release.

### v1.3.1 — October 28, 2026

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
