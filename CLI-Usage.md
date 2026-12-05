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

WorkPilot AI's full pipeline — spec, plan, code, QA — can run entirely from the terminal via the Python backend, without the Electron UI. This suits headless servers, terminal-first workflows, or CI/CD integration.

**Requirements**: Python 3.12+ (enforced by `run.py`), and for the Claude provider, the Claude Code CLI (`claude setup-token` for a long-lived `CLAUDE_CODE_OAUTH_TOKEN`). Other providers need only their API key or own CLI.

**Setup**: from the repository root, `pnpm run install:backend` creates `apps/backend/.venv` and installs the pinned `requirements.lock`. Configuration lives in `.env-files/.env` at the repository root (not under `apps/backend/`).

**Core workflow**, run from `apps/backend/`:

| Step | Command |
|------|---------|
| Create a spec | `python runners/spec_runner.py --interactive` or `--task "..."` |
| List specs | `python run.py --list` |
| Run a build | `python run.py --spec 001` |
| Review changes | `python run.py --spec 001 --review` |
| Run QA manually | `python run.py --spec 001 --qa` |
| Merge | `python run.py --spec 001 --merge` |
| Discard | `python run.py --spec 001 --discard` |

Specs are auto-assessed into three complexity tiers (Simple, Standard, Complex), each with its own phase list, determining how much discovery, context-gathering and self-critique the pipeline runs before coding starts.

Each spec builds in its own isolated git worktree under `.workpilot/worktrees/tasks/<spec>/`, so you can run and test the project there independently before merging.

A running task can be **steered** without stopping it (`python run.py --spec 001 --steer "..."`, optionally scoped to one subtask with `--steer-subtask`), or paused interactively with `Ctrl+C`, or via a `PAUSE` file and a `HUMAN_INPUT.md` instruction file dropped into the spec directory — agents can read but never write this file.

QA validation loops between a reviewer and a fixer until criteria are met, within an iteration budget set by the QA phase's effort level, escalating to a human via `QA_ESCALATION.md` if an issue keeps recurring.

Full reference, including every environment variable: `docs/CLI-USAGE.md` and `docs/CONFIGURATION.md`.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Security](Security)
