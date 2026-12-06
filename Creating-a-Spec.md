# Creating a spec

> 🌍 **English translation is auto-generated on release.** See the [French version](Creating-a-Spec.fr) for the current complete page.

A **spec** is the self-contained contract that tells agents what to build. This page walks through writing one from scratch, the fields it must contain, and how the Spec Creator agent expands a one-line request into a full plan.

<!-- AUTOGEN:NARRATIVE:START -->
A spec is the written foundation WorkPilot AI builds from — it sits at the front of the pipeline (**spec → planner → coder → QA reviewer → QA fixer → human review → merge**) and captures what a task must do before any code is written.

## From the Kanban board

Describing a task on the Kanban board creates its spec automatically: the app reads the card once, may ask up to three clarifying questions, and never blocks the task from starting. Once the spec is ready, you can approve the plan before the agents build it.

## From the command line

The same step is available headlessly via the spec runner, run from `apps/backend/`:

```bash
python runners/spec_runner.py --interactive        # build a spec through prompts
python runners/spec_runner.py --task "Add OAuth"   # build a spec from a one-line task
python runners/spec_runner.py --task "..." --complexity simple   # force a tier
python runners/spec_runner.py --continue 001-feature              # resume an interrupted spec
```

## Complexity tiers

The spec runner assesses how involved a task is and runs a different number of phases accordingly:

| Tier | Phases | When used |
|------|--------|-----------|
| **SIMPLE** | 4: discovery, historical context, quick spec, validation | 1–2 files, single service, no integrations |
| **STANDARD** | 7 (8 with research): discovery, historical context, requirements, context, spec writing, planning, validation | 3–10 files, 1–2 services, minimal integrations |
| **COMPLEX** | 9: the standard set plus research and self-critique | 10+ files, multiple services, external integrations |

The historical context phase reads the project's shared memory (the "brain") and is skipped when memory is turned off.

## What a spec produces

Each spec lives in its own folder, `.workpilot/specs/XXX-name/`, holding `spec.md`, `requirements.json`, `context.json`, `implementation_plan.json`, and later `qa_report.md`. It can be checked on demand with `spec/validate_spec.py --checkpoint all`, and the task that builds it runs isolated in its own git worktree.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Multi-agent pipeline](Multi-Agent-Pipeline)
