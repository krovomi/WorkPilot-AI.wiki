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

## Snapshots, trust score and emergency stop

These guards work the same on every provider (Claude SDK, Codex, Copilot, OpenCode, pi, ACP agents, OpenAI, Google, compatible and local models) and every stack.

- **Snapshots and rollback** — before each agent session (planning, coding, QA) the task's worktree is saved as a hidden git commit; ignored files (`node_modules`, `bin`, `obj`, `.venv`…) are not copied. The card of a paused task lists its snapshots and restores one after confirmation; the replaced state is kept as a snapshot too.
- **Trust score** — each session starts at 100, and each anomaly lowers it: a path outside the project or into the system (−30), a mass deletion (−25), a dangerous command (−20), access to a secret or to the git history (−20), network access, a security configuration changed… At or below the pause threshold (40 by default) the task pauses and a notification says why; at or below the stop threshold (20) the session is stopped and its snapshot restored. The card shows the score and what lowered it.
- **Restricted write mode** — the agent may write only the paths you list (the task's own files stay writable); limits per session cap the files written, the largest file and more.
- **Circuit breaker** — an agent that makes the same tool call with the same arguments and gets the same result five times, without changing a file, is paused; the card names the tool.
- **Stop all agents** — the red button at the foot of the menu while a task runs (Ctrl+Shift+.) pauses every running task, each resumed from its card.
- **Cost budgets** — a project budget per period and a limit per task are checked before every agent session; the task pauses at its limit (« Raise and resume » on the card) and a task that spends without finishing a subtask is paused too.

Settings: **Security & performance → Anomaly Detection** (thresholds and what lowers the score) and **Sandbox** (snapshots, write mode, limits). Design: [agent-safety.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/agent-safety.md), [agent-kill-switch.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/agent-kill-switch.md), [cost-budgets.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/cost-budgets.md).

![Sandbox settings](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/sandbox.png)

## A microVM per task (optional)

Off by default, in **Settings → Sandbox**: each task can run in a Docker Sandboxes microVM (`sbx`) with its own kernel and Docker engine, only its worktree mounted and the network closed to the allowlist. The agent CLIs run inside it with sbx's own keys, Settings shows sbx's status, and the VM is purged with the worktree. It is also what isolates an agent's commands on Windows 11. Design: [os-sandbox.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/os-sandbox.md).

## Approval tiers for pull requests

Each pull request gets a tier read without a model, from its kind, the layers and sensitive paths it touches, its size, its CI and the cross review: **N0** and **N1** merge on their own once everything is green, **N2** and **N3** wait for a person. The tiers start in observe mode; the `approvals` section of `workpilot.policy.yaml` can only make them stricter, and a task's sandbox and refused hosts count among the facts. Dependabot and Renovate PRs take an **express lane** through the same engine, with no task and no model: a green N0 merges at the head that was judged, only when the switch is on. Design: [approval-tiers.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/approval-tiers.md), [express-lane.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/express-lane.md).

---

➡️ Continue: [Customization](Customization)
