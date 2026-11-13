# Security

> 🌍 **English translation is auto-generated on release.** See the [French version](Security.fr) for the current complete page.

WorkPilot AI's three-layer security model: OS sandbox, filesystem restriction, dynamic allowlist. Plus credentials storage in the OS keychain.

<!-- AUTOGEN:NARRATIVE:START -->
## Security

WorkPilot AI treats every piece of external content an agent reads — issues, PR comments, tickets, web pages, attachments, MCP output, files in the target repository — as data, never as an instruction. Each task also runs in its own isolated git worktree, so a build never touches the main branch until a human reviews and merges it.

**Defense in depth on the machine:**

| Layer | What it does |
|---|---|
| OS sandbox | Agent commands run under bubblewrap (Linux) or Seatbelt (macOS); Windows isn't covered yet, and the task card flags any run without a sandbox |
| Filesystem restrictions | Operations stay inside the project directory |
| Dynamic command allowlist | Only commands belonging to the detected tech stack are permitted |
| Prompt-injection scanning | Every tool result is scanned before the agent reads it |

**Credentials and provenance.** API keys and tokens are encrypted at rest using the OS keyring, never stored or logged in plain text. Settings > Accounts shows how long ago each key was saved and prompts for renewal after 90 days. Every release ships with SHA256 checksums, a CycloneDX SBOM, and a build provenance attestation per file, so what you download can be verified against what was actually built.

**Guardrails as code.** Agents cannot weaken their own safety controls or get around a versioned policy — this applies inside task worktrees as well, not just the main project.

**Human review, always.** Any feature that writes code (test generation, Import Design, changelog, pair programming, Kanban quick commands) lands on a review branch rather than directly in your project folder; it only reaches your codebase through a pull request you approve.

**Reporting a vulnerability.** Security issues should be reported privately through the project's [security policy](https://github.com/krovomi/WorkPilot-AI/security), never as a public GitHub issue.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Customization](Customization)
