# Memory system (Graphiti)

> 🌍 **English translation is auto-generated on release.** See the [French version](Memory-System.fr) for the current complete page.

WorkPilot AI uses **Graphiti**, a semantic graph memory system, to retain knowledge across sessions. Agents no longer need to re-discover your project on each task.

<!-- AUTOGEN:NARRATIVE:START -->
## Memory System

WorkPilot AI's agents share a single persistent memory — a long-term "brain" rather than per-session scratch space — so that insight from one build is available to the next, and to a different agent entirely.

The storage is a single **Obsidian vault** plus a companion `graph.json`, served to agents over **MCP**. A dedicated **Memory Manager** agent is responsible for reading and writing it, and all other agents consult the same store rather than keeping their own private notes. This is intentionally the *only* memory store in the system: there is no second, parallel cache to keep in sync.

Retrieval is designed to be cheap by default. **Memory Search** uses a three-layer, progressive lookup:

| Layer | Cost | When it's used |
|---|---|---|
| Index | ~100 tokens | Always checked first |
| Timeline | fetched on demand | When the index points to something relevant |
| Full record | fetched on demand | Only when the detail is actually needed |

This keeps routine lookups nearly free while still allowing an agent to pull the complete history of a past build when it matters.

Memory is configurable but on by default:

| Variable | Purpose |
|---|---|
| `BRAIN_ENABLED` | Set to `false` to turn memory off entirely (default: on) |
| `WORKPILOT_BRAIN_DIR` | Where the vault lives on disk (default: `~/.workpilot/brain`) |

The same shared brain is also what connects WorkPilot to external agent ecosystems: **pi** (pi.dev) joins it natively through its own MCP configuration, and skills authored by **hermes-agent** flow into the project's skill set as candidates for human review rather than being adopted automatically — keeping the shared memory a place agents contribute to, but never one that grants itself trust.

Session History complements this at a narrower scope: it lets you browse and replay individual past agent sessions with full statistics, separate from the cross-session knowledge held in the brain.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Architecture](Architecture)
