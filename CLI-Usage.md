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

WorkPilot AI's full pipeline — spec, plan, code, QA, review, merge — is also reachable from the terminal, which is useful on headless servers or in scripts and CI/CD. The desktop app remains the recommended path for most users since it adds visual task tracking and automatic Python setup, but the CLI exposes the same underlying engine.

### Setup

The backend requires Python 3.12+ and lives in `apps/backend/`. After installing dependencies (`pnpm run install:backend` or `uv pip install -r requirements.lock`), credentials go in `.env-files/.env` at the repository root — for Claude, either `claude setup-token` or a browser sign-in via the Claude Code CLI; other providers just need their own key or CLI.

### Core workflow

| Step | Command |
|------|---------|
| Create a spec | `python runners/spec_runner.py --interactive` (or `--task "..."`) |
| List specs | `python run.py --list` |
| Run a build | `python run.py --spec 001` |
| Review changes | `python run.py --spec 001 --review` |
| Merge | `python run.py --spec 001 --merge` |
| Discard | `python run.py --spec 001 --discard` |

Specs are automatically assessed into **SIMPLE**, **STANDARD**, or **COMPLEX** complexity tiers, each running a different set of planning phases.

### QA, steering, and control

QA validation runs automatically after a build, looping between a QA reviewer and QA fixer within a budget set by the QA phase's effort (it can also be run manually with `--qa`, or skipped with `--skip-qa`). A running task can be steered without pausing it via `python run.py --spec 001 --steer "..."`, or paused interactively (`Ctrl+C`) or by creating a `PAUSE` file in the spec directory.

### Workspace isolation

Every spec builds in its own git worktree under `.workpilot/worktrees/tasks/<spec>/`, so the task can be run and tested there directly before merging into the main project.

Environment variables (provider selection, model routing, integrations, memory) are configured in `.env-files/.env` or the shell, with the full reference in `docs/CONFIGURATION.md`.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Security](Security)
