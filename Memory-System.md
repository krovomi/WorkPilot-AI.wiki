# Memory system (Graphiti)

> 🌍 **English translation is auto-generated on release.** See the [French version](Memory-System.fr) for the current complete page.

WorkPilot AI uses **Graphiti**, a semantic graph memory system, to retain knowledge across sessions. Agents no longer need to re-discover your project on each task.

<!-- AUTOGEN:NARRATIVE:START -->
Based solely on the README's Memory & Context section and the related architecture references, here's the wiki section:

## Memory System

WorkPilot AI gives every agent access to a single shared "brain" rather than per-session scratch memory. The brain is an Obsidian vault plus a `graph.json`, served to agents over MCP (`apps/backend/brain/project_memory.py` is the only module that touches this store — no second memory store is allowed). Insights accumulate across builds and across sessions, so a later task can draw on what an earlier one learned about the same codebase.

A dedicated **Memory Manager** agent owns reads and writes to the vault, keeping it the authoritative source for cross-session knowledge rather than something each agent manages independently.

| Component | Role |
|---|---|
| Obsidian vault + `graph.json` | The shared brain — one store, read and written by all agents |
| MCP server | Exposes the brain to agents without a bespoke protocol |
| Memory Manager agent | Curates and maintains the vault |
| Memory Search | Three-layer progressive retrieval over past builds |
| Session History | Browse and replay past agent sessions with full statistics |

Memory Search is built for token economy: a top-level index costs roughly 100 tokens to query, and WorkPilot only fetches timelines or full build records on demand when the index points to something relevant — avoiding the cost of loading full history into every prompt.

Memory is enabled by default and configurable through environment variables: `BRAIN_ENABLED` turns it off, and `WORKPILOT_BRAIN_DIR` controls where the vault lives on disk (default `~/.workpilot/brain`).

The brain also extends beyond WorkPilot's own agents. **pi** (pi.dev) joins the same shared brain via its own MCP configuration (`~/.pi/agent/mcp.json`), while keeping its project-level trust decisions (`/trust`) separate — WorkPilot never grants that trust on a user's behalf. **hermes-agent** skills are read from the same skills directory used across the product, but any skill hermes authors arrives only as a candidate for human review, never auto-adopted into the shared brain or the pipeline.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Architecture](Architecture)
