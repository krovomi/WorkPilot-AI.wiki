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

Alongside the desktop app, WorkPilot AI ships a Python CLI for headless operation, CI/CD integration, and terminal-only workflows, located under `apps/backend/`. The CLI follows the same pipeline as the desktop app — spec, planner, coder, QA reviewer, QA fixer, human review, merge — but every step is driven by explicit commands instead of the Kanban UI.

Setup requires Python 3.9+ and the Claude Code CLI (`pnpm install -g @anthropic-ai/claude-code`), with credentials configured in `.env-files/.env` using a token from `claude setup-token`.

A typical session:

```bash
cd apps/backend
python runners/spec_runner.py --interactive   # create a spec
python run.py --spec 001                      # run the autonomous build
python run.py --spec 001 --review             # inspect the diff
python run.py --spec 001 --merge              # merge into your project
```

Specs are auto-assessed for complexity, which determines how many phases the build runs:

| Tier | Phases | When used |
|------|--------|-----------|
| **SIMPLE** | 3 | 1–2 files, single service, no integrations |
| **STANDARD** | 6 | 3–10 files, 1–2 services, minimal integrations |
| **COMPLEX** | 8 | 10+ files, multiple services, external integrations |

Builds run in isolated Git worktrees (`.worktrees/workpilot-ai/`), so the main branch is never touched until you explicitly merge or discard. QA validation loops automatically between the QA Reviewer and QA Fixer within a budget tied to the QA phase's effort level, escalating to a human via `QA_ESCALATION.md` if an issue keeps recurring.

A running task can be steered without pausing it — either with `python run.py --spec 001 --steer "..."` (optionally scoped to one subtask with `--steer-subtask`), or by writing to `HUMAN_INPUT.md` in the spec directory. Interactive controls support pausing (`Ctrl+C` once) and immediate exit (`Ctrl+C` twice).

The full reference, including environment variables and integration settings, lives in [docs/CLI-USAGE.md](docs/CLI-USAGE.md).
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Security](Security)
