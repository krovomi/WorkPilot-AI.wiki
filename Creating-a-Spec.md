# Creating a spec

> 🌍 **English translation is auto-generated on release.** See the [French version](Creating-a-Spec.fr) for the current complete page.

A **spec** is the self-contained contract that tells agents what to build. This page walks through writing one from scratch, the fields it must contain, and how the Spec Creator agent expands a one-line request into a full plan.

<!-- AUTOGEN:NARRATIVE:START -->
## Creating a Spec

A spec is the plan WorkPilot AI builds from before any code gets written. You start it from the Kanban board by adding a card and describing, in plain language, what you want — or from the command line with the spec runner. Either way, an agent chain turns that description into a structured spec before coding begins.

From the CLI, specs are created with `spec_runner.py`:

```bash
cd apps/backend
python runners/spec_runner.py --interactive        # answer prompts step by step
python runners/spec_runner.py --task "Add user authentication with OAuth"
python runners/spec_runner.py --continue 001-feature # resume an interrupted spec
```

The runner first assesses how complex the task is, then routes it through a matching set of phases — you can also force a tier with `--complexity`:

| Tier | Phases | Typical scope |
|------|--------|---------------|
| **SIMPLE** | 4: discovery, historical context, quick spec, validation | 1–2 files, single service, no integrations |
| **STANDARD** | 7–8: discovery, historical context, requirements, context, spec writing, planning, validation (+research) | 3–10 files, 1–2 services |
| **COMPLEX** | 9: the standard set plus research and self-critique | 10+ files, multiple services, external integrations |

The historical context phase consults the shared memory (brain) and is skipped if memory is disabled.

Each spec lives in its own directory, `.workpilot/specs/XXX-name/`, holding `spec.md`, `requirements.json`, `context.json`, `implementation_plan.json`, and later the QA artifacts. On the Kanban board, before a card starts its first run, a short AI pre-check reads it and may ask up to three clarifying questions, but never blocks the start. You can approve the resulting plan before the coder begins, and the task runs afterward in its own isolated git worktree so your main branch stays untouched until review and merge.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Multi-agent pipeline](Multi-Agent-Pipeline)
