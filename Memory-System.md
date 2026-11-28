# Memory system (Graphiti)

> 🌍 **English translation is auto-generated on release.** See the [French version](Memory-System.fr) for the current complete page.

WorkPilot AI uses **Graphiti**, a semantic graph memory system, to retain knowledge across sessions. Agents no longer need to re-discover your project on each task.

<!-- AUTOGEN:NARRATIVE:START -->
## Memory System

WorkPilot AI gives every agent a **shared memory** — described in the README as one Obsidian vault and graph that every agent reads and writes, across sessions and across AI providers. Rather than each session starting cold, the memory persists lessons, patterns and context that future planning, coding and QA passes can draw on.

### How memory is governed

Every change to a memory entry is treated as an auditable decision, not a silent edit:

| Action | Behavior |
|---|---|
| Created, forgotten, restored, pinned, merged | Journalled with author and reason |
| Undo | The last automatic change within the hour; a merge at any time; two patterns the learning loop merged within 30 days |
| Forgotten notes | Kept 30 days in a trash before being gone for good |
| Contradiction | A team sync that conflicts with an existing note is flagged; a pair that keeps flip-flopping goes to the maintainers the team names |
| Scope | A memory can be scoped to a specific part of the codebase |

On a team server, project memory follows the same lifecycle, with write access to a project's insights controlled by whoever holds that permission.

### How memory is fed and used

A **learning loop** analyzes each completed build using a model from the project's selected provider, and the resulting lessons feed back into the spec, planning, coding and QA phases. The task panel surfaces exactly which adopted rules, learned patterns and kind-specific checkpoints (e.g., for a bug fix, a refactor, an upgrade) shaped each prompt of a given task — and any of them can be turned off for that task alone. A kind's checkpoints only reach its spec once this repository's own QA history shows that kind of spec recurring.

Memory also integrates with:
- **Insights** and **board ask**, which draw on the same context when answering questions about the codebase or board.
- **Personal coach**, which learns a developer's coding style from git history and lint configuration and passes clear preferences to the coder and QA fixer agents.
- Provider-agnostic **skills** packs, which complement the memory vault with reusable, portable procedures.

Memory can be turned off entirely via `BRAIN_ENABLED=false`, with its storage location configurable through `WORKPILOT_BRAIN_DIR` (default `~/.workpilot/brain`).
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
