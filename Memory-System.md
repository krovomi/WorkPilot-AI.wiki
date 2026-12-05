# Memory system (Graphiti)

> 🌍 **English translation is auto-generated on release.** See the [French version](Memory-System.fr) for the current complete page.

WorkPilot AI uses **Graphiti**, a semantic graph memory system, to retain knowledge across sessions. Agents no longer need to re-discover your project on each task.

<!-- AUTOGEN:NARRATIVE:START -->
## Memory System

WorkPilot AI gives its agents a persistent, shared memory layer rather than letting each session start cold. Memory lives in a single Obsidian vault and graph that every agent — across sessions and across providers — can read and write. A **learning loop** analyzes each completed build with a model from whichever provider is selected, and the lessons it draws feed forward into the spec, planning, coding and QA phases of future work.

Every change to a memory note is journalled, not silent:

| Action | Behavior |
|---|---|
| Created, forgotten, restored, pinned, merged | Logged with author and reason |
| Undo | Automatic changes reversible within the hour; a merge reversible anytime; two patterns merged by the learning loop reversible within 30 days |
| Forgotten notes | Kept 30 days in a trash before permanent removal |
| Conflicting sync | Flagged; a pair of notes that repeatedly flip-flop escalates to the maintainers the team names |
| Scope | A memory note can be scoped to a specific part of the codebase |

On a team server, project memory follows the same lifecycle, with write access governed by whoever is permitted to author the project's insights.

Beyond the general vault, memory surfaces concretely in day-to-day work: the task panel lists, per task, the adopted rules, learned patterns and kind-specific checkpoints (e.g., for a bug fix, refactor or upgrade) that were injected into that task's prompts — and any single one can be turned off for that task alone. A checkpoint for a given task kind only reaches the spec once this repository's own QA history shows that kind of spec recurring, so the system earns its checkpoints from evidence rather than assuming them upfront.

Memory is optional: `BRAIN_ENABLED=false` turns it off, and `WORKPILOT_BRAIN_DIR` controls where the vault is stored (default `~/.workpilot/brain`). On the mobile app, a card's project memory can be pinned, forgotten or restored directly from the phone.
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
