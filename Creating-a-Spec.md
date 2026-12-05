# Creating a spec

> 🌍 **English translation is auto-generated on release.** See the [French version](Creating-a-Spec.fr) for the current complete page.

A **spec** is the self-contained contract that tells agents what to build. This page walks through writing one from scratch, the fields it must contain, and how the Spec Creator agent expands a one-line request into a full plan.

<!-- AUTOGEN:NARRATIVE:START -->
A spec is the starting point of WorkPilot's build pipeline — the written description of what an agent chain will plan, implement and validate. It can be created two ways: from the desktop app, by adding a card to the Kanban board and describing the goal, or from the command line with the spec runner.

## From the Kanban board

Creating a task from Planning, Queue or In Progress starts a spec for it. Before the card first runs, WorkPilot checks the machine (git, commit, account) and has the AI read the card once; it may ask up to three clarifying questions but never blocks the start. If the project requires it, the resulting plan waits for spec approval — by the card's author or, on a team server, by someone else, with as many approvers as the card's criticality needs — before moving on to the coder.

## From the command line

From `apps/backend/`, with the virtual environment active:

```bash
python runners/spec_runner.py --interactive        # build the spec step by step
python runners/spec_runner.py --task "..."          # build it from a task description
python runners/spec_runner.py --continue 001-feature # resume an interrupted spec
```

The spec runner assesses how complex the task is and routes it through a matching set of phases:

| Tier | Phases | Typical case |
|------|--------|--------------|
| **SIMPLE** | 4 (discovery, historical context, quick spec, validation) | 1–2 files, one service, no integrations |
| **STANDARD** | 7–8 (adds requirements, context, planning, optionally research) | 3–10 files, 1–2 services, light integrations |
| **COMPLEX** | 9 (adds research and self-critique) | 10+ files, several services, external integrations |

The historical context phase reads the project's shared memory and is skipped if memory is disabled. Once the spec is written, a build runs against it with `python run.py --spec <id>`, continuing the pipeline into planning, coding, and QA review.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Multi-agent pipeline](Multi-Agent-Pipeline)
