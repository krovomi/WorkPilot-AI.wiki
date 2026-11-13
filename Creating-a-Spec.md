# Creating a spec

> 🌍 **English translation is auto-generated on release.** See the [French version](Creating-a-Spec.fr) for the current complete page.

A **spec** is the self-contained contract that tells agents what to build. This page walks through writing one from scratch, the fields it must contain, and how the Spec Creator agent expands a one-line request into a full plan.

<!-- AUTOGEN:NARRATIVE:START -->
## Creating a Spec

Every task begins with a spec: a written definition of what should be built, created either through the Kanban board or from the command line before any code is touched. From the backend directory, run the spec runner interactively or with a task description:

```bash
python runners/spec_runner.py --interactive
python runners/spec_runner.py --task "Add user authentication with OAuth"
```

The spec runner assesses the task's complexity automatically and routes it through a matching set of phases — you can also force a tier with `--complexity simple`.

| Tier | Phases | When used |
|------|--------|-----------|
| **Simple** | 4: discovery, historical context, quick spec, validation | 1–2 files, single service, no integrations |
| **Standard** | 7 (8 with research): discovery, historical context, requirements, context, spec writing, planning, validation | 3–10 files, 1–2 services, minimal integrations |
| **Complex** | 9: the standard set plus research and self-critique | 10+ files, multiple services, external integrations |

The historical context phase draws on the shared brain (memory) and is skipped automatically when memory is disabled.

A spec's artifacts live under `.workpilot/specs/<id>-<name>/` in the target project — `spec.md`, `requirements.json`, `context.json`, `implementation_plan.json` and later, QA reports. This directory is deliberately excluded from version control.

An interrupted spec can be resumed rather than restarted:

```bash
python runners/spec_runner.py --continue 001-feature
```

Once written, a spec can be validated directly:

```bash
python spec/validate_spec.py --spec-dir <your-project>/.workpilot/specs/001-feature --checkpoint all
```

From the desktop app, creating a task on the Kanban board drives the same pipeline: the spec is produced first, and you can approve the resulting plan before the planner hands off to the coder, QA reviewer and QA fixer.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Multi-agent pipeline](Multi-Agent-Pipeline)
