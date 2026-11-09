# Security

> 🌍 **English translation is auto-generated on release.** See the [French version](Security.fr) for the current complete page.

WorkPilot AI's three-layer security model: OS sandbox, filesystem restriction, dynamic allowlist. Plus credentials storage in the OS keychain.

<!-- AUTOGEN:NARRATIVE:START -->
## Security

WorkPilot AI treats every task as code that an LLM writes and runs on the user's machine, so security is built around three protected assets, in order: the user's machine and credentials, the git repository the task touches, and — in team server mode — the isolation between tenants.

**Execution sandboxing.** Agent commands run confined by the OS: bubblewrap on Linux, Seatbelt on macOS. Windows isn't covered yet, and the Kanban card for a task flags it explicitly when it runs without a sandbox. Filesystem operations are restricted to the project directory, and a dynamic command allowlist permits only the commands relevant to the detected tech stack — nothing else is runnable.

**Credentials.** API keys and tokens are never stored in plain text: they're encrypted at rest using the OS keyring. The Accounts settings page shows how long ago each key was saved and prompts for renewal after 90 days.

**Review and provenance.** Any code an agent generates lands on an isolated branch and reaches the user's project only through a reviewed pull request — never a direct write to the working branch. Each release ships with:

| Artifact | Purpose |
|---|---|
| SHA256 checksums | Verify download integrity |
| CycloneDX SBOM | Inventory of included packages |
| Build provenance attestation | Verifiable build origin per file (`gh attestation verify`) |

**Reporting.** Vulnerabilities must be reported privately through the process in `docs/SECURITY.md` — never as a public issue. The detailed rules that contributors and coding agents themselves must follow are maintained in `docs/rules/security.md`.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Customization](Customization)
