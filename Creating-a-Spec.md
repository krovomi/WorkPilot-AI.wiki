# Creating a spec

> 🌍 **English translation is auto-generated on release.** See the [French version](Creating-a-Spec.fr) for the current complete page.

A **spec** is the self-contained contract that tells agents what to build. This page walks through writing one from scratch, the fields it must contain, and how the Spec Creator agent expands a one-line request into a full plan.

<!-- AUTOGEN:NARRATIVE:START -->
## Creating a Spec

Before any agent writes code, WorkPilot AI generates a **spec**: a structured specification of the work, derived from your task description and refined through planning. Specs are created either from the desktop Kanban board (describe a task, then review the AI-generated spec before implementation begins) or from the CLI, run from `apps/backend/`:

```bash
python runners/spec_runner.py --interactive   # create a spec interactively
python runners/spec_runner.py --task "Add user authentication with OAuth"
```

### Complexity tiers

The spec runner automatically assesses task complexity and selects a phase count accordingly (overridable with `--complexity`):

| Tier | Phases | When used |
|------|--------|-----------|
| **SIMPLE** | 3 | 1–2 files, single service, no integrations |
| **STANDARD** | 6 | 3–10 files, 1–2 services, minimal integrations |
| **COMPLEX** | 8 | 10+ files, multiple services, external integrations |

### Task kind and workflow

A spec's **kind** — `feature`, `bug_fix`, `hotfix`, `investigation`, `run`, `refactoring`, `test`, `docs`, or `spike` — is decided without a model call, from category, imported item type, or wording, and is shown and editable on the card. The kind selects which declarative workflow actually runs: a bug fix reproduces the failure first, an investigation produces a read-only report with no code, a RUN writes a procedure for human review before it is played back.

### Approval and continuation

Each spec lives in its own directory (`.workpilot/specs/XXX-name/`, untracked), holding `spec.md`, `requirements.json`, `context.json`, and later `implementation_plan.json` and QA artifacts. The **Spec Approval Workflow** lets you review and approve the AI-generated specification before implementation starts. An interrupted spec resumes without redoing completed work:

```bash
python runners/spec_runner.py --continue 001-feature
```

Once approved, the spec drives the rest of the pipeline — planning, coding in an isolated git worktree, QA review, and fix — through to merge.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Multi-agent pipeline](Multi-Agent-Pipeline)
