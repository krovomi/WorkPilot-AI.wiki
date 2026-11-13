# Troubleshooting

> 🌍 **English translation is auto-generated on release.** See the [French version](Troubleshooting.fr) for the current complete page.

Common issues, diagnostic commands, log locations, and how to open a good bug report.

<!-- AUTOGEN:NARRATIVE:START -->
## Troubleshooting

WorkPilot AI ships with a few built-in paths for diagnosing problems before escalating.

**Installation and setup.** Step-by-step install instructions, provider connection issues, and Windows-specific notes are collected in [docs/INSTALLATION.md](../docs/INSTALLATION.md). If a provider shows as disconnected, check the first-run wizard's connection status first — it reports honestly which providers are actually reachable rather than assuming configuration succeeded.

**Build and task issues.** For a task stuck or behaving unexpectedly, the CLI exposes inspection and control points: `python run.py --spec 001 --review` shows what changed, `--qa-status` shows where QA validation stands, and `--discard` abandons a build cleanly. A task can be paused (`Ctrl+C` once, or a `PAUSE` file in the spec directory) and resumed without re-running completed phases.

**Workspace state.** Because every task runs in its own git worktree under `.workpilot/worktrees/tasks/<spec>/`, a broken or stale workspace can usually be isolated and discarded without touching the main branch. The Kanban's **Purge** function reclaims disk space held by worktrees of finished cards.

**CI failures.** A red build on a task branch surfaces in its own Kanban column (**Red Build**), and a red check or review thread on an opened PR is routed back to the QA fixer automatically rather than requiring manual intervention.

**Verification before reporting success.** `pnpm verify` runs the same checks as CI (lint, formatting, targeted tests, typecheck) locally before pushing, which is the fastest way to confirm whether a failure is environmental or a real regression.

| Symptom | Where to look |
|---|---|
| Provider won't connect | First-run wizard / Settings > Accounts |
| Install or platform issue | `docs/INSTALLATION.md` |
| Task stuck or unclear state | `run.py --spec <id> --review` / `--qa-status` |
| CI red on a task branch | **Red Build** column on the Kanban |
| Local check before pushing | `pnpm verify` |

To report a security vulnerability, never use a public issue — follow the process in `docs/SECURITY.md`.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Roadmap](Roadmap)
