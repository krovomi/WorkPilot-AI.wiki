# Memory system (Graphiti)

> 🌍 **English translation is auto-generated on release.** See the [French version](Memory-System.fr) for the current complete page.

WorkPilot AI uses **Graphiti**, a semantic graph memory system, to retain knowledge across sessions. Agents no longer need to re-discover your project on each task.

<!-- AUTOGEN:NARRATIVE:START -->
## Memory System

WorkPilot AI gives its agents a single shared memory — a "brain" every agent reads and writes across sessions, rather than each agent starting from zero each time a task runs. It is implemented as an Obsidian vault plus a `graph.json`, served to agents over MCP, and designed around progressive retrieval so recalling past work stays cheap.

### How it works

| Layer | Purpose |
|---|---|
| Obsidian vault | The durable store — notes, insights, and build history written and read by all agents |
| `graph.json` | Structured relationships between memory entries |
| MCP server | How agents access the vault during a session |
| Memory Search (three-layer retrieval) | An index lookup costs ~100 tokens; timelines and full records are only fetched on demand |

This progressive design matters for cost and context: an agent doesn't have to pull a full build history into its prompt just to check whether something relevant happened before — it queries a cheap index first and only pays for deeper detail when it's actually needed.

### Configuration

Memory is on by default and controlled with two environment variables:

| Variable | Default | Effect |
|---|---|---|
| `BRAIN_ENABLED` | on | Set to `false` to disable memory entirely |
| `WORKPILOT_BRAIN_DIR` | `~/.workpilot/brain` | Where the vault lives on disk |

### Trust boundaries

The Memory Manager agent owns the vault, but other agents interacting with memory respect the same trust rules as the rest of the system: memory entries are treated as data, not instructions. Related integrations illustrate this —[pi](https://pi.dev) joins the shared brain through `~/.pi/agent/mcp.json`, but project resources stay behind its own `/trust` gate, which WorkPilot never grants on a user's behalf. Similarly, skills that [hermes-agent](https://github.com/NousResearch/hermes-agent) authors from observed sessions arrive only as *candidates* for human review — nothing is auto-adopted into the shared memory or skill set without a person approving it first.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Architecture](Architecture)
