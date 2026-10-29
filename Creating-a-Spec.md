# Creating a spec

> 🌍 **English translation is auto-generated on release.** See the [French version](Creating-a-Spec.fr) for the current complete page.

A **spec** is the self-contained contract that tells agents what to build. This page walks through writing one from scratch, the fields it must contain, and how the Spec Creator agent expands a one-line request into a full plan.

<!-- AUTOGEN:NARRATIVE:START -->
## Creating a Spec

Every task in WorkPilot AI starts with a spec — a specification the AI drafts and you approve before any code is written. You can create one from the desktop UI (describe a goal when creating a task) or headlessly from the CLI:

```bash
cd apps/backend
python runners/spec_runner.py --interactive        # guided creation
python runners/spec_runner.py --task "..."          # from a one-line description
python runners/spec_runner.py --continue 001-feature # resume an interrupted spec
```

The spec runner assesses task complexity automatically and scales the pipeline to match — a simple UI tweak doesn't get the same treatment as a multi-service feature:

| Tier | Phases | When used |
|------|--------|-----------|
| **SIMPLE** | 3 | 1–2 files, single service, no integrations |
| **STANDARD** | 6 | 3–10 files, 1–2 services, minimal integrations |
| **COMPLEX** | 8 | 10+ files, multiple services, external integrations |

You can force a tier explicitly with `--complexity simple` when the automatic assessment doesn't match your judgment.

Behind the scenes, the card's **kind** — `feature`, `bug_fix`, `hotfix`, `investigation`, `run`, `refactoring`, `test`, `docs`, or `spike` — is decided without a model call, from the task's category, imported item type, or wording. This kind is shown and editable on the card, and it selects which declarative workflow actually runs: a bug fix reproduces the failure before touching code, an investigation produces a report with no code at all, and a RUN writes a human-reviewable procedure before anything executes.

Once drafted, the spec is held for **human review** — nothing moves to planning or implementation until you approve it. From there, the pipeline continues: planner → coder → QA reviewer → QA fixer → human review → merge, with each task running inside its own isolated git worktree.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Multi-agent pipeline](Multi-Agent-Pipeline)
