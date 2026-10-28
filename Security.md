# Security

> 🌍 **English translation is auto-generated on release.** See the [French version](Security.fr) for the current complete page.

WorkPilot AI's three-layer security model: OS sandbox, filesystem restriction, dynamic allowlist. Plus credentials storage in the OS keychain.

<!-- AUTOGEN:NARRATIVE:START -->
## Security

WorkPilot runs LLM agents that read external content, write code, and execute commands on the user's machine, so security is organized around a layered threat model rather than a single feature: protect the user's machine and credentials first, then the repository (every task runs in an isolated git worktree, keeping the main branch safe), then — in server mode — tenant isolation between users.

**Defense in depth**

| Layer | What it enforces |
|---|---|
| Untrusted content | Issues, PR comments, tickets, web pages, attachments, and MCP output are cleaned and quoted before entering a prompt — never executed as instructions |
| Declared tool rights | Each agent type only gets the tools it declares, enforced identically across every provider |
| Secrets | Credentials live in vaults (OS keychain, `safeStorage`, encrypted server storage) and are redacted from logs, prompts, errors, and PRs; a pre-commit hook scans every staged file |
| Path & process safety | Writes are confined to the project/spec/temp roots; paths are resolved (symlinks included) before being checked; subprocesses run without shell interpolation |
| OS Sandbox | Agent commands run under bubblewrap (Linux) or Seatbelt (macOS): writes stay in the worktree, SSH keys/tokens are hidden, network access goes through a filtering proxy. A missing sandbox is reported on the card, and `WORKPILOT_SANDBOX=required` refuses to start instead of running unprotected. Windows isn't covered yet |
| Server mode | Every route requires an explicit permission; clients never pass a filesystem path, only a `project_id` the server resolves; another tenant's project returns 404, never 403; the backend binds to `127.0.0.1` with explicit CORS |
| Electron | `contextIsolation` and `sandbox` are on, `nodeIntegration` is off; every IPC channel is a typed, constant-named call revalidated in the main process; the renderer never chooses an executable to launch or sees a stored secret's value |
| Supply chain | Pinned GitHub Actions, vendored code with locked checksums, and CodeQL/Bandit/pip-audit/pnpm audit that never get disabled to pass CI |

**Reporting and releases**

All releases ship with SHA256 checksums, and VirusTotal scan results are included once scanning is configured for the repository. A vulnerability should be reported through the project's [Security Policy](docs/SECURITY.md) — never through a public issue — and no unpatched vulnerability details are published in an issue, PR, commit, or doc.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Customization](Customization)
