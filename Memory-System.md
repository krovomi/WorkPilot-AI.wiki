# Memory system (Graphiti)

> 🌍 **English translation is auto-generated on release.** See the [French version](Memory-System.fr) for the current complete page.

WorkPilot AI uses **Graphiti**, a semantic graph memory system, to retain knowledge across sessions. Agents no longer need to re-discover your project on each task.

<!-- AUTOGEN:NARRATIVE:START -->
Memory in WorkPilot AI is a **shared brain** — a single Obsidian vault and graph that every agent reads and writes, across sessions and across AI providers. It carries forward lessons from one build to the next rather than starting each task cold.

**How it's used**

| Stage | What memory contributes |
|---|---|
| Spec | A historical-context phase reads the vault before writing the spec (skipped if memory is off) |
| Plan / code / QA | Lessons feed directly into these phases |
| Learning loop | After each build, a model (from whichever provider is active) analyses the run and distills lessons back into the vault |
| Task panel | Lists the adopted rules, learned patterns and kind-specific checkpoints (bug fix, refactor, upgrade…) a task's prompts carried; any one can be turned off for that task alone |
| Skills | Provider-agnostic skill packs sit alongside the memory system |

**Lifecycle and governance**

Every memory decision — created, forgotten, restored, pinned, merged — is journalled with its author and reason, and can be reversed: the last automatic change within the hour, a merge at any time, or two patterns the learning loop merged within 30 days. Forgotten notes aren't deleted outright; they sit in a trash for 30 days first. A memory can also be scoped to a specific part of the code rather than the whole project.

On a team server, project memory follows the same lifecycle, decided by whoever holds permission to write the project's insights. If a team sync contradicts an existing note, it's flagged; a pair of notes that keeps flip-flopping is escalated to the maintainers the team names. The mobile app lets a team member pin, forget or restore a project's memory entries directly.

**Controls**

- `BRAIN_ENABLED` (default on) turns memory off entirely.
- `WORKPILOT_BRAIN_DIR` sets where the vault lives (default `~/.workpilot/brain`).

Design rationale lives in `docs/architecture/memory-lifecycle.md`.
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
