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

For headless operation, CI/CD pipelines, or terminal-only workflows, WorkPilot AI's backend ships a full command-line path through the same pipeline the desktop app drives — spec creation, autonomous build, QA, review, and merge — all from `apps/backend/`.

### Typical flow

```bash
cd apps/backend
python runners/spec_runner.py --interactive   # create a spec interactively
python run.py --spec 001                      # run the autonomous build
python run.py --spec 001 --qa                 # run QA validation
python run.py --spec 001 --review             # review what changed
python run.py --spec 001 --merge              # merge into your project
```

`run.py` requires Python 3.12+ and reads `.env-files/.env` at the repository root. For the Claude provider, sign in with the Claude Code CLI (`claude`, then `/login`) or generate a long-lived token with `claude setup-token`; other providers only need their own key or CLI.

### What the CLI covers

| Area | Capability |
|---|---|
| **Specs** | Interactive or task-described spec creation, complexity tiers (SIMPLE/STANDARD/COMPLEX), resuming an interrupted spec |
| **Builds** | List specs and status (`--list`), run a spec, cap iterations |
| **QA** | Automatic reviewer/fixer loop with a per-effort pass budget, manual QA runs, status checks, human escalation on repeat issues |
| **Workspace** | Each spec builds in its own isolated git worktree (`.workpilot/worktrees/tasks/<spec>/`); test there before merging or discarding |
| **Steering** | Send a message into the next coder/QA-fixer session without pausing the task (`--steer`, `--steer-subtask`) |
| **Interactive control** | Pause with `Ctrl+C`, or drop a `PAUSE` file and a `HUMAN_INPUT.md` for the next session to pick up |
| **Validation** | `spec/validate_spec.py` checks a spec directory against its checkpoints |

Environment variables (provider selection, model/effort overrides, integrations, the shared memory vault) are set in `.env-files/.env` at the repo root or in the shell; a value already set in the environment is never overwritten by the file.

The full reference, including every flag and variable, lives in [docs/CLI-USAGE.md](https://github.com/krovomi/WorkPilot-AI/blob/main/docs/CLI-USAGE.md).
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Security](Security)
