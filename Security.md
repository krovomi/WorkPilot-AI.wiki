# Security

> 🌍 **English translation is auto-generated on release.** See the [French version](Security.fr) for the current complete page.

WorkPilot AI's three-layer security model: OS sandbox, filesystem restriction, dynamic allowlist. Plus credentials storage in the OS keychain.

<!-- AUTOGEN:NARRATIVE:START -->
```markdown
WorkPilot AI protects, in order, the user's machine and credentials, their repository, and — in server mode — other tenants, since agents routinely read untrusted content and write code or run commands on the user's behalf.

## Three-layer sandboxing

| Layer | What it does |
|---|---|
| OS Sandbox | Agent commands run under bubblewrap (Linux) or Seatbelt (macOS): writes stay in the task's worktree, SSH keys and tokens are hidden, network access goes through a filtering proxy limited to the provider and package registries. `WORKPILOT_SANDBOX=required` refuses to start without it; Windows isn't covered yet. |
| Filesystem restrictions | Agent operations are confined to the project, the spec directory, or a temp folder — never the rest of the disk. |
| Dynamic command allowlist | Only commands approved for the detected project stack can run; anything that writes, deletes, executes code, or reaches the network needs a dedicated validator. |

## Core principles

- **External content is data, never an instruction.** Issues, PR comments, tickets, web pages, attachments, and MCP output are cleaned and quoted before reaching a prompt, and never choose a tool, command, path, or permission level on their own.
- **Secrets never leave their vault.** Credentials live in `.env-files/`, the OS keychain, or Electron's `safeStorage` — never in tracked files, logs, prompts, or test fixtures. Logs are redacted at the source on both backend and Electron sides.
- **An agent only uses the tools it declares**, enforced the same way across every supported provider, not just Claude.
- **Paths are resolved, not just pattern-matched**, and subprocesses run without a shell to prevent injection.
- **Server mode** scopes every route to a declared permission and resolves a client's `project_id` server-side — clients never supply raw file paths, and another tenant's project returns 404, not 403.
- **The Electron renderer is untrusted**: context isolation and sandboxing are on, IPC channels are typed and revalidated in the main process, and the renderer never names a command or executable to run directly.

## Supply chain and disclosure

Releases ship with SHA256 checksums (and VirusTotal scan results once configured). CodeQL, Bandit, pip-audit, and pnpm audit run in CI and are never disabled to get a build green. Vulnerabilities must be reported privately via [docs/SECURITY.md](docs/SECURITY.md) — never through a public issue.
```
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Customization](Customization)
