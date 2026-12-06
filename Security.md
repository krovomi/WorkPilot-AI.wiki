# Security

> 🌍 **English translation is auto-generated on release.** See the [French version](Security.fr) for the current complete page.

WorkPilot AI's three-layer security model: OS sandbox, filesystem restriction, dynamic allowlist. Plus credentials storage in the OS keychain.

<!-- AUTOGEN:NARRATIVE:START -->
## Security

WorkPilot runs AI agents that read external content and execute commands on the user's machine, so protections are layered to keep the user's machine, repository, and (in server mode) other tenants' data safe.

**Sandboxing.** Agent commands run under an OS sandbox — bubblewrap on Linux, Seatbelt on macOS — and a task's card indicates when it runs without one. On Windows 11, isolation comes from an optional, off-by-default Docker Sandboxes microVM per task (Settings > Sandbox): its own kernel and Docker engine, only the task's worktree mounted, network access limited to the task's allowlist, and a command that times out is stopped inside the VM too. The microVM also starts without the host's credentials.

**Containment and trust.** Beyond the sandbox:

| Mechanism | Purpose |
|---|---|
| Filesystem restrictions | Operations stay inside the project directory |
| Dynamic command allowlist | Only commands of the detected stack are permitted |
| Snapshots | Hidden git commit of the worktree before each agent session |
| Trust score | Starts at 100 per session, lowered by anomalies; below a threshold the task pauses or the session stops and its snapshot is restored |

Restricted write mode and per-session limits live in Settings > Sandbox; a snapshot can also be restored by hand from a task's card.

**Secrets.** API keys and tokens are encrypted at rest via the OS keyring (or Windows DPAPI under WSL without one). Settings > Accounts shows how long ago each key was saved and suggests renewing it past 90 days.

**Supply chain.** Every release ships SHA256 checksums, a CycloneDX SBOM, and a build provenance attestation per file, so a downloaded artifact can be verified against its source.

**Reporting.** Vulnerabilities must be reported through the documented security policy (`docs/SECURITY.md`), never as a public issue.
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
