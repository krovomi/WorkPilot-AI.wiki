# Security

> 🌍 **English translation is auto-generated on release.** See the [French version](Security.fr) for the current complete page.

WorkPilot AI's three-layer security model: OS sandbox, filesystem restriction, dynamic allowlist. Plus credentials storage in the OS keychain.

<!-- AUTOGEN:NARRATIVE:START -->
Security is layered: an OS sandbox (bubblewrap on Linux, Seatbelt on macOS) isolates every agent command so writes stay inside the task's worktree, credentials are hidden from the process, and network access is restricted to the configured provider and package registries through a filtering proxy. When no sandbox is available on the host, the task card reports this at launch, and setting `WORKPILOT_SANDBOX=required` prevents the build from starting rather than running unprotected. Windows support for this layer is still pending.

On top of the sandbox, filesystem operations are restricted to the project directory, and a dynamic command allowlist only permits commands appropriate to the stack WorkPilot has detected for the project — an agent cannot reach for arbitrary system commands outside that set.

Credential handling follows the same discipline throughout the stack:

| Aspect | Behavior |
|---|---|
| Storage | Keys and tokens are encrypted at rest via the OS keyring |
| Renderer exposure | The UI only ever learns that a key is configured, never its value |
| Connection tests | Run inside the Electron main process, not the renderer |
| Key reuse | A saved key is only ever sent to the base URL it was saved for; changing the URL requires re-entering the key |
| Key age | Settings > Accounts shows how long ago each API key was saved and prompts a renewal reminder after 90 days |

The renderer-to-main boundary is treated as untrusted: only the app's own page can reach an IPC handler, any path received from the interface is resolved (including symlinks) and must fall inside a registered project or a folder chosen through a native dialog, and the interface itself never selects which executable gets launched — a tool or backend path entered in settings is verified before execution.

Supply-chain integrity is addressed at release time: every release ships SHA256 checksums, a CycloneDX SBOM, and a build provenance attestation per file (verifiable with `gh attestation verify <file> --repo krovomi/WorkPilot-AI`), plus VirusTotal scan results once that scan is configured for the repository.

Vulnerabilities are handled through a private disclosure process described in `docs/SECURITY.md` — never filed as a public issue.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Customization](Customization)
