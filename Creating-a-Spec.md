# Creating a spec

> 🌍 **English translation is auto-generated on release.** See the [French version](Creating-a-Spec.fr) for the current complete page.

A **spec** is the self-contained contract that tells agents what to build. This page walks through writing one from scratch, the fields it must contain, and how the Spec Creator agent expands a one-line request into a full plan.

<!-- AUTOGEN:NARRATIVE:START -->
## Creating a Spec

Before any code is written, WorkPilot AI turns a plain-language task description into a **spec** — a structured, reviewable specification that the planner and coder agents build from. Specs can be created from the desktop app (describe a task on the Kanban board) or from the CLI:

```bash
python runners/spec_runner.py --interactive
# or
python runners/spec_runner.py --task "Add user authentication with OAuth"
```

### Complexity tiers

The spec runner assesses how much process a task needs and routes it through one of three phase sets:

| Tier | Phases | Typical scope |
|------|--------|---------------|
| **SIMPLE** | 4 (discovery, historical context, quick spec, validation) | 1–2 files, single service, no integrations |
| **STANDARD** | 7–8 (discovery, historical context, requirements, context, spec writing, planning, validation, optional research) | 3–10 files, 1–2 services, light integrations |
| **COMPLEX** | 9 (the standard set plus research and self-critique) | 10+ files, multiple services, external integrations |

A `--complexity` flag can force a tier (e.g. for a trivial UI fix), and `--continue` resumes a spec that was interrupted partway through. The historical-context phase draws on the shared memory vault and is skipped automatically when memory is disabled.

### What comes out of it

Each spec lives in its own folder (`.workpilot/specs/XXX-name/`) containing the spec document, its requirements, gathered context, and — once planning runs — an implementation plan. Each requirement is tagged with a traceable `FR-###` identifier, which later gets linked to the files and tests that satisfy it.

### Approval before implementation

Specs are not built automatically the moment they're generated: the **Spec Approval Workflow** lets a human review the AI-generated specification — and the plan derived from it — before the coder agent starts implementing, so scope and intent are confirmed up front rather than caught during review.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Multi-agent pipeline](Multi-Agent-Pipeline)
