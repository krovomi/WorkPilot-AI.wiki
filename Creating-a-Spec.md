# Creating a spec

> 🌍 **English translation is auto-generated on release.** See the [French version](Creating-a-Spec.fr) for the current complete page.

A **spec** is the self-contained contract that tells agents what to build. This page walks through writing one from scratch, the fields it must contain, and how the Spec Creator agent expands a one-line request into a full plan.

<!-- AUTOGEN:NARRATIVE:START -->
## Creating a Spec

A task in WorkPilot AI begins with a **spec**: before any code is written, the AI analyzes the request and produces a specification that is reviewed and approved before implementation starts (the **Spec Approval Workflow**). This gives a human checkpoint at the cheapest possible point in the pipeline.

Specs can be created from the desktop UI or headlessly from the CLI:

```bash
cd apps/backend
python runners/spec_runner.py --interactive        # guided, interactive
python runners/spec_runner.py --task "Add OAuth login"  # from a task description
python runners/spec_runner.py --continue 001-feature     # resume an interrupted spec
```

Each spec is assessed for complexity, which determines how many phases the build will run through:

| Tier | Phases | Typical scope |
|------|--------|---------------|
| **SIMPLE** | 3 | 1–2 files, single service, no integrations |
| **STANDARD** | 6 | 3–10 files, 1–2 services, minimal integrations |
| **COMPLEX** | 8 | 10+ files, multiple services, external integrations |

Beyond complexity, a spec also carries a **task kind** — `feature`, `bug_fix`, `hotfix`, `investigation`, `run`, `refactoring`, `test`, `docs`, or `spike` — decided deterministically at creation time rather than by a model call. The kind is shown on the card and can be edited, and it selects which declarative workflow actually runs: a bug fix starts by reproducing the issue, an investigation produces a report with no code changes, and a RUN writes a procedure for a human to read before any command executes.

Spec artifacts live under `.workpilot/specs/<id>-<name>/` (git-ignored), including `spec.md`, `requirements.json`, `context.json`, and later the implementation plan and QA reports. The spec pipeline also supports plan resumption, `FR-###` requirement traceability, and `[NEEDS CLARIFICATION]` markers for points the spec writer couldn't resolve on its own.

Once approved, the spec hands off to the Planner, which breaks it into phased subtasks for the Coder to implement.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Multi-agent pipeline](Multi-Agent-Pipeline)
