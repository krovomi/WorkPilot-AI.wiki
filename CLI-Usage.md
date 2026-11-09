# CLI usage

> 🌍 **English narrative is auto-generated on release.** See the [French version](CLI-Usage.fr) for the current full content.

WorkPilot AI ships a CLI for headless use and CI/CD integration.

<!-- AUTOGEN:CLI:START -->
```
Source: `docs/CLI-USAGE.md`
```
<!-- AUTOGEN:CLI:END -->

<!-- AUTOGEN:NARRATIVE:START -->
## CLI Usage

WorkPilot AI's full pipeline — spec, plan, build, QA, review, merge — is also driven entirely from the terminal via the Python backend in `apps/backend/`, without the Electron desktop UI. This suits headless servers, terminal-first workflows, or CI/CD integration, though the desktop app remains the recommended path for most users since it adds visual task tracking and automatic environment setup.

### Core workflow

| Step | Command |
|------|---------|
| Create a spec | `python runners/spec_runner.py --interactive` or `--task "..."` |
| List specs | `python run.py --list` |
| Run a build | `python run.py --spec 001` |
| Review changes | `python run.py --spec 001 --review` |
| Merge | `python run.py --spec 001 --merge` |
| Discard | `python run.py --spec 001 --discard` |

### Requirements and setup

Python 3.12+ is required (`run.py` refuses to start on older versions). For the Claude provider, the Claude Code CLI must be installed and signed in (`claude setup-token`); other providers need only their own key or CLI. Setup involves creating a virtual environment in `apps/backend/` (`pnpm run install:backend` or `uv pip install -r requirements.lock`) and configuring `.env-files/.env` at the repository root.

### Spec complexity tiers

The spec runner assesses task complexity automatically, choosing a SIMPLE (4-phase), STANDARD (7–8 phase), or COMPLEX (9-phase) pipeline based on file count, number of services, and integrations involved.

### Builds, QA, and control

Each spec runs in its own isolated git worktree under `.workpilot/worktrees/tasks/<spec>/`, so you can test the feature directly in that workspace before merging. QA validation loops automatically between a QA Reviewer and QA Fixer within a budget tied to the QA phase's effort level, escalating to a human if issues persist. Running tasks can be steered with `--steer` messages, paused via `Ctrl+C` or a `PAUSE` file, or given instructions through `HUMAN_INPUT.md`.

Environment variables (provider selection, model routing, integrations, memory settings) are read from `.env-files/.env` or the shell; the full reference lives in `docs/CONFIGURATION.md`.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Security](Security)
