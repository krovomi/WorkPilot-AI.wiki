# Security

> 🌍 **English translation is auto-generated on release.** See the [French version](Security.fr) for the current complete page.

WorkPilot AI's three-layer security model: OS sandbox, filesystem restriction, dynamic allowlist. Plus credentials storage in the OS keychain.

<!-- AUTOGEN:NARRATIVE:START -->
## Security

WorkPilot AI runs AI agents that write code and execute commands on the user's machine, so the platform applies several layers of defense before, during and after each agent session.

**Execution isolation.** Agent commands run inside an OS sandbox — bubblewrap on Linux, Seatbelt on macOS — and the task card flags any run that proceeds without one. An optional, off-by-default **Docker Sandboxes** mode runs each task in a dedicated microVM with its own kernel and Docker engine, mounting only the task's worktree and closing the network to an allowlist; on Windows 11 this is what provides command isolation. Every task also runs in its own git worktree, so the main branch stays untouched until a human reviews and merges the pull request.

**Runtime guardrails.** Filesystem writes are restricted to the project directory, and a dynamic command allowlist permits only the commands relevant to the detected stack. Before each agent session, the task's worktree is snapshotted as a hidden git commit. Every session starts with a trust score of 100 that drops on anomalies; if it falls below a threshold, the session stops and the snapshot is restored. Restricted write modes and per-session limits are configurable under Settings > Sandbox, and any snapshot can be restored manually from the task card.

| Layer | Mechanism |
|---|---|
| Process isolation | bubblewrap / Seatbelt, optional Docker microVM per task |
| Filesystem | Confined to the project directory |
| Commands | Dynamic allowlist scoped to the project's stack |
| Session integrity | Pre-session snapshot + trust score with auto-restore |

**Credentials and supply chain.** API keys and tokens are encrypted at rest via the OS keyring, and Settings > Accounts flags keys older than 90 days for renewal. Every release publishes SHA256 checksums, a CycloneDX SBOM and a per-file build provenance attestation, so downloaded binaries can be independently verified.

**Reporting.** Vulnerabilities must be reported through the process in `docs/SECURITY.md`, never as a public issue; the detailed rules followed by contributors and coding agents live in `docs/rules/security.md`.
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
