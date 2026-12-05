# Troubleshooting

> 🌍 **English translation is auto-generated on release.** See the [French version](Troubleshooting.fr) for the current complete page.

Common issues, diagnostic commands, log locations, and how to open a good bug report.

<!-- AUTOGEN:NARRATIVE:START -->
## Troubleshooting

WorkPilot AI treats most interruptions as recoverable states, not failures — a stopped build keeps its progress and tells you why it stopped rather than silently disappearing.

**Interrupted builds.** Closing the app, a crash, or a team server restart pauses any build in progress. At the next launch (or sign-in, on a team server), WorkPilot lists what was interrupted: provider, model, how it stopped (closed, crashed, or stopped by you), and where it resumes. Builds the app can safely resume are ticked by default; a build that would fail immediately — an expired Claude sign-in, a missing spec folder — is unticked with the reason shown. Cards read **Interrupted**, never "Stuck," with a **Resume** button; Settings > Agent Settings controls whether this happens automatically (Ask me, Resume all, Resume none).

**Stuck or runaway agents.** An agent that repeats the same tool call with the same result is paused automatically by the circuit breaker, on every provider. "Stop all agents" (Ctrl+Shift+.) pauses every running task at once, each resumable from its card.

**Provider failures.** With automatic failover enabled, a task stopped by a rate limit, a spent quota, a refused key, or a lost connection resumes on the next account in your ordered chain, picking up at the phase where it stopped.

**CI failures.** A task branch whose CI goes red surfaces in its own **Red Build** column on the Kanban board rather than silently blocking; self-healing and bisect agents can investigate from there.

| Symptom | Where to look |
|---|---|
| Build paused after a close/crash | Resume prompt at launch |
| Server run interrupted | Desktop or mobile resume list |
| Agent looping | Circuit breaker / Stop all agents |
| Rate limit, bad key | Account failover chain |
| CI red on a task branch | Red Build column |
| Install/provider setup | [docs/INSTALLATION.md](../docs/INSTALLATION.md) |
| Green on Linux, red on Windows | [docs/windows-development.md](../docs/windows-development.md) |

Security vulnerabilities are reported through [docs/SECURITY.md](../docs/SECURITY.md), never as a public issue.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Roadmap](Roadmap)
