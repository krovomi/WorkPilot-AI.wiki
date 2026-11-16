# Memory system (Graphiti)

> 🌍 **English translation is auto-generated on release.** See the [French version](Memory-System.fr) for the current complete page.

WorkPilot AI uses **Graphiti**, a semantic graph memory system, to retain knowledge across sessions. Agents no longer need to re-discover your project on each task.

<!-- AUTOGEN:NARRATIVE:START -->
## Memory System

WorkPilot AI gives its agents a single, shared memory across the whole pipeline rather than letting each agent reason from scratch on every task. This "brain" is a persistent Obsidian vault and graph (`graph.json`) that every agent — spec writer, planner, coder, QA reviewer, QA fixer — reads from and writes to, regardless of which AI provider is handling the task.

### What it stores and how it's used

| Component | Role |
|---|---|
| Obsidian vault + `graph.json` | The single memory store, shared across sessions and providers |
| Build memory | A learning loop analyzes each completed build (using whichever provider is configured) and extracts lessons |
| `mem-search` | How agents query the vault for relevant prior context |
| Skills packs | Provider-agnostic, reusable procedures layered on top of memory |

Lessons learned from a build feed forward into later phases: the spec, the plan, the generated code, and QA all benefit from what previous tasks revealed about the codebase. During spec creation, a dedicated "historical context" phase consults this memory to ground new specs in what's already been learned about the project — this phase is automatically skipped when memory is disabled.

### Configuration

Memory is on by default and can be controlled via environment variables:

| Variable | Default | Purpose |
|---|---|---|
| `BRAIN_ENABLED` | `true` | Set to `false` to disable the shared memory entirely |
| `WORKPILOT_BRAIN_DIR` | `~/.workpilot/brain` | Where the vault is stored on disk |

### Related features built on memory

Two companion features extend the same philosophy: the **personal coach** learns a user's coding style per language from their git history and lint configuration, feeding clear stylistic preferences to the coder and QA fixer; and **review lessons** let a corrected review thread or a rejected plan become a candidate rule — but only a human can adopt it, and only adopted rules ever reach the agents' prompts.
<!-- AUTOGEN:NARRATIVE:END -->

---

## Memory lifecycle and team conflicts

Every decision about a project's memory (created, edited, forgotten, restored, pinned, merged, archived) is a line of a plain journal kept in the shared brain, with its author (you, an agent, the sync, the learning loop) and its reason; each memory has its own history.

- **Forget** puts the note in a trash for 30 days, from which **Restore** puts it back (with a warning if it contradicts a current memory).
- **Pin** (50 per project) protects a memory from any automatic removal.
- The **Lifecycle** tab of Context shows the journal; the Memories tab has the actions on each memory.
- A note brought by a team sync that contradicts a note of the project (« always » against « never », two values for the same setting, opposite recommendations) is detected without a model, offline. Safe cases settle themselves (the pinned note, the safer pattern or the much more recent note wins); the others wait side by side until you keep one, write the canonical note or say it is not a conflict. A model can give its opinion on request, never decide.

Design: [memory-lifecycle.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/memory-lifecycle.md).

---

➡️ Continue: [Architecture](Architecture)
