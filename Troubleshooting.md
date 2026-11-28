# Troubleshooting

> 🌍 **English translation is auto-generated on release.** See the [French version](Troubleshooting.fr) for the current complete page.

Common issues, diagnostic commands, log locations, and how to open a good bug report.

<!-- AUTOGEN:NARRATIVE:START -->
Troubleshooting

WorkPilot AI ships two layers of diagnostics: checks the app runs for you automatically, and documents to consult when something still doesn't work.

## Before a task even starts

Before a Kanban card first runs, the app checks the machine (git, commit state, account configuration) and has the AI read the card once, which may ask up to three clarifying questions — but this check never blocks the task from starting. If a provider isn't actually connected, the first-run wizard reports that honestly rather than letting you assume it's ready.

## While a task is running

| Mechanism | What it catches | What happens |
|---|---|---|
| Circuit breaker | An agent repeating the same tool call with the same result | Pauses the task, on any provider |
| Trust score (Sandbox) | Anomalous agent behavior during a session | Session stops and its pre-session snapshot is restored, or the task pauses below a threshold |
| Cost budgets | A task spending without progress, or hitting its budget | Task pauses, or steps down to a lighter model |
| Automatic failover | Rate limits, spent quotas, refused keys, lost connections | Task resumes on another account or the next provider in your failover chain, at the phase where it stopped |
| Red Build column | Project CI failing on a task's branch | Card surfaces in its own Kanban column |
| "Stop all agents" | Need to halt everything | Sidebar button or Ctrl+Shift+. pauses every running task (and server-started runs) |

An invalid `workpilot.policy.yaml` pauses every task rather than silently ignoring the policy. Snapshots can also be restored manually from a card in Settings > Sandbox.

## After a build, or when CI disagrees with your machine

If local results differ from CI, especially on Windows, consult the Linux-vs-Windows pitfalls listed in the Windows development notes — local runs don't surface everything CI does. A red PR check or review thread on a task's own pull request is routed back to the QA fixer rather than merged or force-fixed.

## Where to go next

- **Installation issues** (setup, provider connection, Windows-specific problems): `docs/INSTALLATION.md`
- **CLI/headless usage**: `docs/CLI-USAGE.md`
- **Reporting a security vulnerability**: `docs/SECURITY.md` — never a public issue
- **Everything else**: the [GitHub Discussions](https://github.com/krovomi/WorkPilot-AI/discussions) board or [Issues](https://github.com/krovomi/WorkPilot-AI/issues)
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Roadmap](Roadmap)
