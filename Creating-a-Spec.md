# Creating a spec

> 🌍 **English translation is auto-generated on release.** See the [French version](Creating-a-Spec.fr) for the current complete page.

A **spec** is the self-contained contract that tells agents what to build. This page walks through writing one from scratch, the fields it must contain, and how the Spec Creator agent expands a one-line request into a full plan.

<!-- AUTOGEN:NARRATIVE:START -->
## Creating a Spec

Every WorkPilot AI build starts from a spec: before any code is written, the system turns your task description into a structured specification that the Planner, Coder, and QA agents will follow. You can create one from the desktop app by describing a task on the Kanban board, or from the CLI:

```bash
python runners/spec_runner.py --interactive
python runners/spec_runner.py --task "Add user authentication with OAuth"
```

### Complexity tiers

WorkPilot AI automatically assesses how much process a task needs, scaling the number of phases accordingly (you can also force a tier with `--complexity`):

| Tier | Phases | When used |
|------|--------|-----------|
| **SIMPLE** | 3 | 1–2 files, single service, no integrations |
| **STANDARD** | 6 | 3–10 files, 1–2 services, minimal integrations |
| **COMPLEX** | 8 | 10+ files, multiple services, external integrations |

### What a spec contains

A spec lives in its own directory (`.workpilot/specs/XXX-name/`) and accumulates the artifacts of each stage: `spec.md`, `requirements.json`, `context.json`, and later `implementation_plan.json`, `qa_report.md`, and `QA_FIX_REQUEST.md`. Requirements are traceable through `FR-###` identifiers, and anything ambiguous in the task description is flagged with `[NEEDS CLARIFICATION]` markers rather than guessed at.

If a spec session is interrupted, it can be resumed instead of restarted:

```bash
python runners/spec_runner.py --continue 001-feature
```

### Review before building

Once the spec is generated, it enters the **Spec Approval Workflow**: you review and approve the AI-generated specification before implementation begins, giving you a checkpoint to correct scope or requirements before the Planner breaks the work into subtasks and the autonomous pipeline starts.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Multi-agent pipeline](Multi-Agent-Pipeline)
