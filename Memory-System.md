# Memory system (Graphiti)

> 🌍 **English translation is auto-generated on release.** See the [French version](Memory-System.fr) for the current complete page.

WorkPilot AI uses **Graphiti**, a semantic graph memory system, to retain knowledge across sessions. Agents no longer need to re-discover your project on each task.

<!-- AUTOGEN:NARRATIVE:START -->
## Memory System

WorkPilot AI's memory is a single shared brain, not per-agent scratchpads: every specialized agent — Planner, Coder, QA Reviewer/Fixer, and the rest — reads from and writes to one persistent store that survives across sessions and across builds. It is implemented as an Obsidian vault paired with a `graph.json`, exposed over MCP so any agent in the pipeline can query or update it mid-task.

### How agents use it

| Layer | Purpose |
|---|---|
| Obsidian vault + `graph.json` | The durable record — insights, past decisions, and relationships between them |
| MCP server | The interface agents use to read/write the vault during a session |
| Three-layer progressive retrieval (Memory Search) | Avoids flooding context: a lightweight index (~100 tokens) is checked first, with timelines and full records fetched only when actually needed |

This progressive retrieval is what keeps the memory system cheap by default — agents aren't forced to pull full historical records just to check whether something relevant exists.

### Where it plugs into the pipeline

During spec creation, the **historical context** phase consults the brain before writing requirements, so new specs can build on precedent from earlier builds in the same project. This phase is automatically skipped when memory is disabled.

### Interaction with other tools

- **Skills System**: skills live separately under `.agents/skills/`, served provider-agnostically to the Kanban command bar and mirrored per harness (Claude Code, Copilot, Codex, Cursor, Gemini). hermes-agent and pi read skills from that same directory, and join the shared brain as regular participants — but a skill authored by hermes-agent arrives only as a *candidate* for human review, never auto-adopted into memory.
- **pi**: joins the shared brain via `~/.pi/agent/mcp.json`, though project resources stay gated behind pi's own `/trust`, which WorkPilot never grants on pi's behalf.

### Configuration

| Variable | Default | Effect |
|---|---|---|
| `BRAIN_ENABLED` | on | Set to `false` to disable memory entirely |
| `WORKPILOT_BRAIN_DIR` | `~/.workpilot/brain` | Where the vault is stored on disk |

The **Memory Manager** agent is the one described as "the shared brain" itself — it's the component responsible for keeping the vault consistent as every other agent reads and writes to it.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Architecture](Architecture)
