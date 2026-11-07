# Memory system (Graphiti)

> 🌍 **English translation is auto-generated on release.** See the [French version](Memory-System.fr) for the current complete page.

WorkPilot AI uses **Graphiti**, a semantic graph memory system, to retain knowledge across sessions. Agents no longer need to re-discover your project on each task.

<!-- AUTOGEN:NARRATIVE:START -->
## Memory System

WorkPilot AI treats agent memory as a single **shared brain** rather than per-session context. The system is built around one Obsidian vault plus a `graph.json` index, served to every agent over MCP so that insights persist across sessions instead of being discarded when a task ends.

### Components

| Component | Role |
|---|---|
| **Memory Manager (agent)** | The shared brain: one Obsidian vault read and written by all agents |
| **Obsidian vault + `graph.json`** | The storage layer — a single source of memory, not duplicated per agent |
| **MCP server** | Serves the vault to agents so reads/writes are consistent across providers |
| **Memory Search (`mem-search`)** | Three-layer progressive retrieval — an index costs roughly 100 tokens, with timelines and full records fetched only on demand |
| **Context Management** | Builds task context with file-relevance ranking and dependency-graph analysis, working alongside memory |

### Behavior

- Agents **retain insights across sessions** — a build can draw on what previous builds learned about the codebase, rather than starting cold.
- Retrieval is **progressive and cost-aware**: the system queries a cheap index first, and only pulls full historical records when the task actually needs them, keeping token usage down.
- Memory is **configurable** via environment variables:

| Variable | Purpose |
|---|---|
| `BRAIN_ENABLED` | Set to `false` to turn memory off (on by default) |
| `WORKPILOT_BRAIN_DIR` | Where the vault lives (default: `~/.workpilot/brain`) |

### Ecosystem integration

Other components read from the same brain rather than maintaining their own store:
- **hermes-agent** and **pi** join the shared brain alongside native WorkPilot agents.
- **Review Lessons**: review threads fixed through PR follow-up, or feedback from rejected plans, can become rule *candidates* — but these only enter the shared brain once a human adopts them, keeping unreviewed suggestions out of what agents trust.
- **Session History** lets you browse and replay past agent sessions with full statistics, complementing the vault's longer-term memory.

The design favors a single authoritative store (no second memory system) and deliberate, human-gated promotion of new "lessons" into shared knowledge, rather than automatic self-modification of agent memory.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Architecture](Architecture)
