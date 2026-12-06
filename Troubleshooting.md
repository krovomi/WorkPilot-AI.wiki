# Troubleshooting

> 🌍 **English translation is auto-generated on release.** See the [French version](Troubleshooting.fr) for the current complete page.

Common issues, diagnostic commands, log locations, and how to open a good bug report.

<!-- AUTOGEN:NARRATIVE:START -->
## Troubleshooting

WorkPilot AI ships with several built-in diagnostics, but the primary troubleshooting resource is the installation guide: [docs/INSTALLATION.md](https://github.com/krovomi/WorkPilot-AI/blob/main/docs/INSTALLATION.md) covers requirements, install methods, AI provider setup, Windows-specific notes, and common fixes (currently available in French).

### Where to look, by symptom

| Symptom | Where to check |
|---|---|
| Provider won't connect or sign in fails | **Settings > AI accounts**: shows each provider's sign-in state, whether it answers, usage and key age |
| Task stuck mid-run after a crash or close | App restart prompt / **Interrupted** cards on the board — see why it stopped and resume |
| Agent repeating the same action | The **circuit breaker** auto-pauses an agent that repeats an identical tool call with the same result |
| Need to halt everything | **"Stop all agents"** (sidebar button or Ctrl+Shift+.) pauses every running task |
| Governance file rejected | An invalid `workpilot.policy.yaml` pauses every task until corrected |
| Rate limits / spent quota / lost connection | Automatic failover moves the task to the next configured account or provider, resuming at the phase where it stopped |
| CI failing on a task's branch | **Red Build** column on the Kanban board, with self-healing bisection naming the first bad commit |
| Budget exceeded | Cost budgets pause the task at its limit, with an option to step down to a lighter model |

### Logs and audit trails

- Settings > Guardrails exports the policy audit trail (daily/weekly counts, including circuit-breaker trips) as CSV or JSON.
- Rate-limit monitor (in Analytics) tracks account usage and switching.
- Secrets are never written to logs, prompts, or error messages — logs are redacted by design, so troubleshooting output should never need to mask keys manually.

### Command-line diagnostics

From `apps/backend/`, `python run.py --list` shows every spec and its status, `python run.py --spec <id> --qa-status` checks QA state, and `python spec/validate_spec.py --spec-dir <dir> --checkpoint all` validates a spec directly. Full reference: [docs/CLI-USAGE.md](https://github.com/krovomi/WorkPilot-AI/blob/main/docs/CLI-USAGE.md).

### Reporting problems

For bugs or unexpected behavior, open a [GitHub issue](https://github.com/krovomi/WorkPilot-AI/issues) or ask in [Discussions](https://github.com/krovomi/WorkPilot-AI/discussions). Security vulnerabilities must **never** be filed as a public issue — follow the private disclosure process in [docs/SECURITY.md](https://github.com/krovomi/WorkPilot-AI/blob/main/docs/SECURITY.md) instead.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Roadmap](Roadmap)
