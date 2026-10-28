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

For headless operation, CI/CD pipelines, or terminal-only workflows, WorkPilot AI's full pipeline — spec creation, build, QA, review, and merge — is available without the desktop UI, driven entirely from `apps/backend/`.

### Typical flow

```bash
cd apps/backend
python runners/spec_runner.py --interactive   # create a spec interactively
python run.py --spec 001                      # run the autonomous build
python run.py --spec 001 --qa                  # run QA validation
python run.py --spec 001 --review              # review what changed
python run.py --spec 001 --merge               # merge the finished worktree
```

### Key areas

| Area | What it does |
|---|---|
| **Spec creation** | `runners/spec_runner.py` assesses task complexity (SIMPLE/STANDARD/COMPLEX) and generates a phased spec; supports `--continue` to resume an interrupted spec |
| **Builds** | `run.py --spec <id>` drives the agent pipeline (planner → coder → QA) inside an isolated git worktree; `--list` shows all specs and their status |
| **QA loop** | Reviewer and Fixer alternate automatically within a pass budget set by the QA phase's effort level; a recurring issue escalates to a human via `QA_ESCALATION.md` instead of looping forever |
| **Workspace management** | Each build lives in its own git worktree; `--review`, `--merge`, and `--discard` let you inspect, integrate, or drop the result without touching your main branch |
| **Interactive control** | A running build can be paused (`Ctrl+C` once) or steered with a `PAUSE` file and a `HUMAN_INPUT.md` note dropped into the spec directory |

### Setup essentials

Running the CLI requires Python 3.12+ and the Claude Code CLI, a virtual environment under `apps/backend/`, and credentials in `apps/backend/.env-files/.env` (copied from the `.example` file, never committed). A Claude OAuth token comes from `claude setup-token`; other providers are configured through their own API keys.

The full reference — environment variables, integrations (Linear, GitLab), and the shared memory ("brain") settings — lives in [docs/CLI-USAGE.md](docs/CLI-USAGE.md).
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Security](Security)
