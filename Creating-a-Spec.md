# Creating a spec

> 🌍 **English translation is auto-generated on release.** See the [French version](Creating-a-Spec.fr) for the current complete page.

A **spec** is the self-contained contract that tells agents what to build. This page walks through writing one from scratch, the fields it must contain, and how the Spec Creator agent expands a one-line request into a full plan.

<!-- AUTOGEN:NARRATIVE:START -->
Creating a Spec

A spec is the plan the agent chain works from before any code is written. You can start one from the desktop app's Kanban board (describe the task on a card) or from the CLI:

```bash
python runners/spec_runner.py --interactive
python runners/spec_runner.py --task "Add user authentication with OAuth"
```

Each spec lives under `.workpilot/specs/XXX-name/` in your project (ignored by git), holding `spec.md`, `requirements.json`, `context.json`, `implementation_plan.json`, and later the QA artifacts (`qa_report.md`, `QA_FIX_REQUEST.md`).

## Complexity tiers

WorkPilot assesses the task and routes it through one of three phase sets, or you can force one with `--complexity`:

| Tier | Phases | When used |
|------|--------|-----------|
| **SIMPLE** | 4: discovery, historical context, quick spec, validation | 1–2 files, single service, no integrations |
| **STANDARD** | 7 (8 with research): discovery, historical context, requirements, context, spec writing, planning, validation | 3–10 files, 1–2 services, minimal integrations |
| **COMPLEX** | 9: the standard set plus research and self-critique | 10+ files, multiple services, external integrations |

The historical context phase reads the shared brain (project memory) and is skipped if memory is disabled.

## Continuing and validating

An interrupted spec resumes without repeating finished phases:

```bash
python runners/spec_runner.py --continue 001-feature
```

Once written, a spec can be checked independently:

```bash
python spec/validate_spec.py --spec-dir <your-project>/.workpilot/specs/001-feature --checkpoint all
```

From the spec, the pipeline continues to the planner, coder, QA reviewer and fixer, then human review before merge — each task running in its own isolated git worktree.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Multi-agent pipeline](Multi-Agent-Pipeline)
