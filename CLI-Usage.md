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

WorkPilot AI's full pipeline — spec → planner → coder → QA reviewer → QA fixer → human review → merge — can run entirely headless from the terminal, driven by the Python backend in `apps/backend/`. This suits terminal-first workflows, headless servers, and CI/CD integration; the desktop UI remains the recommended path for visual task tracking.

### Setup

After installing Python 3.12+ and the provider's CLI (Claude Code, Codex, etc.), set up the backend environment with `pnpm run install:backend` (or `uv venv && uv pip install -r requirements.lock` by hand from `apps/backend/`). Credentials live in `.env-files/.env` at the repository root — not under `apps/backend/`.

### Core workflow

| Step | Command |
|------|---------|
| Create a spec | `python runners/spec_runner.py --interactive` or `--task "..."` |
| List specs | `python run.py --list` |
| Run a build | `python run.py --spec 001` |
| Review changes | `python run.py --spec 001 --review` |
| Run/check QA | `python run.py --spec 001 --qa` / `--qa-status` |
| Merge | `python run.py --spec 001 --merge` |
| Discard | `python run.py --spec 001 --discard` |

The spec runner assesses task complexity automatically (Simple, Standard, or Complex), choosing how many planning phases to run. Each spec builds in its own isolated git worktree under `.workpilot/worktrees/tasks/<spec>/`, so you can run and test the project there directly before merging.

### Steering and control

A running task can be steered without pausing it (`python run.py --spec 001 --steer "..."`, optionally scoped to a subtask), or paused interactively (`Ctrl+C`) or via a `PAUSE` file, with instructions dropped into `HUMAN_INPUT.md` for the next session to pick up.

### Configuration

Environment variables control the default provider, model routing, integrations (Linear, GitLab) and the shared memory ("brain") store; the full list is documented in `docs/CONFIGURATION.md`.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Security](Security)
