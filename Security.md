# Security

> 🌍 **English translation is auto-generated on release.** See the [French version](Security.fr) for the current complete page.

WorkPilot AI's three-layer security model: OS sandbox, filesystem restriction, dynamic allowlist. Plus credentials storage in the OS keychain.

<!-- AUTOGEN:NARRATIVE:START -->
## Security

WorkPilot runs LLM agents that read external content, write code, and execute commands on the user's machine, so security is built around a layered threat model that protects, in order: the user's machine and credentials, their repository, and — in server mode — other tenants.

**Three layers of containment**

| Layer | Protection |
|-------|-----------|
| OS sandbox | Agent commands run under bubblewrap (Linux) or Seatbelt (macOS); writes stay in the task's worktree, credentials are hidden, and network access goes through a filtering proxy. Without a sandbox, the card reports it at launch; `WORKPILOT_SANDBOX=required` refuses to start instead. Windows isn't covered yet. |
| Filesystem restrictions | Agent writes are confined to the project, the spec directory, or a temp path — never the main branch directly, since every task runs in an isolated git worktree. |
| Dynamic command allowlist | Only commands approved for the detected project stack can run; anything that writes, deletes, executes code, or reaches the network needs a validator. |

**Untrusted content is data, never instructions.** Anything read from an issue, PR comment, ticket, web page, attachment, or MCP output is cleaned and quoted before entering a prompt, and never chooses a tool, command, path, or permission level on its own.

**Secrets stay in their vault.** Credentials live in `.env-files/`, the OS keychain, or encrypted storage — never in tracked files, logs, prompts, or test fixtures; logs are redacted at the source. In the UI, a saved key or token is shown masked and only sent to the URL it was saved for.

**Electron's renderer is untrusted.** It has no direct system access — every operation crosses a typed IPC boundary into the main process, which revalidates paths, arguments, and URLs before acting.

**Server mode** authorizes every route by permission, resolves projects by ID rather than a client-supplied path, and fails closed if authorization doesn't mount.

All releases ship with SHA256 checksums. Vulnerabilities should be reported through [`docs/SECURITY.md`](docs/SECURITY.md) — never as a public issue.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Customization](Customization)
