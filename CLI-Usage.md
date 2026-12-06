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

WorkPilot AI runs headlessly through its Python backend, useful for terminal workflows, headless servers, or CI/CD integration. The desktop UI is recommended for most users; the CLI trades visual task tracking for scriptability.

### Prerequisites

Python 3.12+ is required (`run.py` refuses to start on older versions). The Claude provider needs the Claude Code CLI; other providers only need their API key or own CLI. Setup runs from `apps/backend/`, with a virtual environment installed via `uv pip install -r requirements.lock` (or `pnpm run install:backend` from the repo root). Configuration lives in `.env-files/.env` at the repository root — not under `apps/backend/`.

### Core workflow

| Step | Command |
|------|---------|
| Create a spec | `python runners/spec_runner.py --interactive` or `--task "..."` |
| Run a build | `python run.py --spec 001` |
| Review changes | `python run.py --spec 001 --review` |
| Merge | `python run.py --spec 001 --merge` |
| Discard | `python run.py --spec 001 --discard` |

The spec runner assesses complexity automatically (SIMPLE, STANDARD, COMPLEX tiers), each routing through a different set of phases, from quick discovery-and-spec for small UI fixes up to research and self-critique for larger, multi-service changes.

### QA and steering

QA validation runs automatically after chunks complete (`--qa`, `--qa-status`, or `--skip-qa`), looping between a QA reviewer and QA fixer until approval, within an iteration budget set by the QA phase's effort level. A running task can be steered without pausing it via `python run.py --spec 001 --steer "..."`, optionally scoped to a single subtask. Interactive control uses Ctrl+C to pause, or file-based alternatives (`PAUSE`, `HUMAN_INPUT.md`) for scripted environments.

### Workspace isolation

Each spec builds in its own git worktree under `.workpilot/worktrees/tasks/<spec>/`, so the project's main branch stays untouched until a merge. Environment variables (provider selection, model overrides, integrations, memory settings) are documented in full in `docs/CONFIGURATION.md`.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Security](Security)
