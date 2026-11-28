# Creating a spec

> 🌍 **English translation is auto-generated on release.** See the [French version](Creating-a-Spec.fr) for the current complete page.

A **spec** is the self-contained contract that tells agents what to build. This page walks through writing one from scratch, the fields it must contain, and how the Spec Creator agent expands a one-line request into a full plan.

<!-- AUTOGEN:NARRATIVE:START -->
## Creating a Spec

Every task in WorkPilot AI begins as a **spec**: a structured artifact that captures what should be built before any code is written. A spec is created either from the Kanban board (describe a task and let the pipeline take over) or from the command line with `python runners/spec_runner.py`, run from `apps/backend/` with the backend's virtual environment active.

When creating a spec from the CLI, you can work interactively, from a one-line task description, or resume a spec that was interrupted:

```bash
python runners/spec_runner.py --interactive
python runners/spec_runner.py --task "Add user authentication with OAuth"
python runners/spec_runner.py --continue 001-feature
```

The spec runner assesses how complex the task is and routes it through one of three phase sets:

| Tier | Phases | Typical scope |
|------|--------|---------------|
| **Simple** | 4 — discovery, historical context, quick spec, validation | 1–2 files, single service, no integrations |
| **Standard** | 7 (8 with research) — discovery, historical context, requirements, context, spec writing, planning, validation | 3–10 files, 1–2 services, minimal integrations |
| **Complex** | 9 — the standard set plus research and self-critique | 10+ files, multiple services, external integrations |

The historical context phase draws on the shared memory vault (the "brain") and is skipped automatically when memory is turned off. Complexity can also be forced explicitly, e.g. `--task "Fix button color" --complexity simple`.

Everything a spec produces — `spec.md`, `requirements.json`, `context.json`, `implementation_plan.json` and later QA artifacts — lives under `.workpilot/specs/<id>-<name>/` in the target project, which git ignores. Once a spec is ready, it moves into the build pipeline: `python run.py --spec <id>` runs it autonomously, with `--review`, `--qa` and `--merge` covering the steps that follow, each in its own isolated git worktree under `.workpilot/worktrees/tasks/<spec>/`.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Multi-agent pipeline](Multi-Agent-Pipeline)
