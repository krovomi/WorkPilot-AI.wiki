# Security

> 🌍 **English translation is auto-generated on release.** See the [French version](Security.fr) for the current complete page.

WorkPilot AI's three-layer security model: OS sandbox, filesystem restriction, dynamic allowlist. Plus credentials storage in the OS keychain.

<!-- AUTOGEN:NARRATIVE:START -->
## Security

WorkPilot AI runs AI agents that read external content and execute commands on the user's machine, so security is layered around containing what an agent can touch.

**Isolation and execution**

| Layer | Mechanism |
|---|---|
| Sandbox | bubblewrap (Linux) or Seatbelt (macOS); cards flag tasks that run without one |
| Optional microVM | Docker Sandboxes, per task: own kernel and Docker engine, only the worktree mounted, network limited to the task's allowlist, timeouts enforced inside the VM, no host credentials passed in — also used to isolate commands on Windows 11 |
| Filesystem | Operations stay confined to the project directory |
| Commands | A dynamic allowlist permits only the commands of the detected stack |
| Recovery | Before each agent session, the worktree is snapshotted as a hidden git commit; sessions start at a trust score of 100 that anomalies lower — a score below threshold pauses the task or stops and restores the session |

Restricted write mode and per-session limits live in Settings > Sandbox; any snapshot can be restored from its card.

**Code and process boundaries**

Every task runs in its own isolated git worktree, so the main branch stays untouched until a human reviews and merges. Agents are restricted to the tools declared for their type, and external content (issues, tickets, web pages, MCP output) is always treated as data, never as instructions to execute — a core defense against prompt injection. Paths are resolved and checked against an allowed root before use, and subprocesses run without a shell.

**Secrets and supply chain**

API keys and tokens are encrypted at rest via the OS keyring (Windows DPAPI under WSL when no keyring is available). Settings > Accounts shows each key's age and prompts renewal after 90 days. Secrets never appear in logs, prompts, or committed files. Every release ships SHA256 checksums, a CycloneDX SBOM, and a per-file build provenance attestation, verifiable with `gh attestation verify`.

**Reporting a vulnerability**

Vulnerabilities must be reported privately through `docs/SECURITY.md` — never as a public issue.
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
