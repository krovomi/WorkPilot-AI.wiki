# Troubleshooting

> 🌍 **English translation is auto-generated on release.** See the [French version](Troubleshooting.fr) for the current complete page.

Common issues, diagnostic commands, log locations, and how to open a good bug report.

<!-- AUTOGEN:NARRATIVE:START -->
## Troubleshooting

WorkPilot AI ships several built-in channels for diagnosing problems, rather than a single troubleshooting page, and they differ by where the issue shows up.

**Installation and setup.** The authoritative source is [docs/INSTALLATION.md](docs/INSTALLATION.md), which covers requirements, install methods, provider setup, Windows-specific notes and troubleshooting steps (currently in French). The [CLI usage guide](docs/CLI-USAGE.md) also lists prerequisites — Python 3.12+ is required and `run.py` refuses to start on an older version — and the Claude provider needs the Claude Code CLI installed and signed in via `claude setup-token`.

**Running tasks.** A task stopped by a rate limit, a spent quota, a refused key or a lost connection resumes automatically on another account if automatic failover is enabled; otherwise, check **AI accounts** in Settings to see which providers are connected, their usage and key age. The **circuit breaker** pauses an agent that repeats the same tool call with the same result, and **"Stop all agents"** (sidebar button, Ctrl+Shift+.) halts every running task so it can be resumed from its card.

**Build and CI issues.** A **Red Build** column on the Kanban board surfaces tasks whose CI failed on their branch. Self-healing agents can bisect a CI failure in a temporary worktree to name the first bad commit, and flaky tests are flagged by a dedicated detective agent with a proposed fix card.

**Policy or governance blocks.** An invalid `workpilot.policy.yaml` pauses every task; the Guardrails audit trail in Settings (exportable as CSV/JSON) records every decision, including circuit-breaker trips, to help identify why a run was blocked.

| Symptom | Where to look |
|---|---|
| Can't install / provider won't connect | [docs/INSTALLATION.md](docs/INSTALLATION.md) |
| Task stuck or stopped mid-run | AI accounts, failover chain, circuit breaker |
| CI fails on a task branch | Red Build column, self-healing bisect |
| All tasks paused unexpectedly | `workpilot.policy.yaml` validity, Guardrails audit trail |

To report a security vulnerability, never open a public issue — follow [docs/SECURITY.md](docs/SECURITY.md) instead.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Roadmap](Roadmap)
