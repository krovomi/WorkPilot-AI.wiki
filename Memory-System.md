# Memory system (Graphiti)

> 🌍 **English translation is auto-generated on release.** See the [French version](Memory-System.fr) for the current complete page.

WorkPilot AI uses **Graphiti**, a semantic graph memory system, to retain knowledge across sessions. Agents no longer need to re-discover your project on each task.

<!-- AUTOGEN:NARRATIVE:START -->
## Memory System

WorkPilot AI gives its agents a persistent, shared memory rather than treating every build as a blank slate. The memory lives in a single vault — modeled as an Obsidian vault and graph — that every agent reads and writes, across sessions and across AI providers. After each build, a learning loop analyzes what happened using the selected provider's model, and the resulting lessons feed forward into the spec, the plan, the coding phase and QA for future tasks.

Every change to a memory note is journalled with its author and reason, and most changes can be undone: an automatic edit within the last hour, a merge at any time, or two similar patterns the learning loop merged within 30 days. Forgotten notes aren't deleted outright — they sit in a trash for 30 days before being purged for good. A memory entry can also be scoped to a specific part of the codebase rather than applying globally, and if a team sync contradicts an existing note, it's flagged; a note that keeps flip-flopping is escalated to the maintainers the team has designated.

| Setting | Purpose |
|---|---|
| `BRAIN_ENABLED` | Turns memory off entirely (on by default) |
| `WORKPILOT_BRAIN_DIR` | Location of the vault (defaults to `~/.workpilot/brain`) |

On a team server, project memory follows the same lifecycle, but write access is governed by whoever is allowed to author the project's insights. From the mobile app, a team member can pin, forget, or restore a memory note directly from a task card.

At the task level, each card's panel lists the specific rules, learned patterns, and task-kind checkpoints (e.g., for a bug fix, refactor, or upgrade) that were pulled into that task's prompts — any of which can be disabled for that task alone. A kind's checkpoints only get surfaced once QA history shows that kind of spec repeatedly running into the same issue. Provider-agnostic **skill packs** complement this memory, carrying reusable procedures that aren't tied to any single AI provider.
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
