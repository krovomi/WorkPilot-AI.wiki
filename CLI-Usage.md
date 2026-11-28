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

WorkPilot AI exposes the same spec → plan → code → QA pipeline from the terminal for headless servers, scripted workflows, and CI/CD integration, as an alternative to the desktop UI.

**Setup** requires Python 3.12+ (`run.py` refuses older versions) and, for the Claude provider, the Claude Code CLI. From `apps/backend/`, create the virtual environment with `pnpm run install:backend` (or `uv pip install -r requirements.lock`), then configure `.env-files/.env` at the repository root — not under `apps/backend/` — with provider credentials such as `CLAUDE_CODE_OAUTH_TOKEN`.

**Creating specs** with `runners/spec_runner.py` (`--interactive`, `--task "..."`, `--complexity`, or `--continue <spec>`) automatically assesses complexity into three tiers:

| Tier | Phases | Typical scope |
|------|--------|----------------|
| SIMPLE | 4 | 1–2 files, no integrations |
| STANDARD | 7–8 | 3–10 files, 1–2 services |
| COMPLEX | 9 | 10+ files, multiple services, external integrations |

**Running and managing builds** goes through `run.py`: `--list` to see specs, `--spec <id>` to run, `--max-iterations` to cap iterations, `--qa`/`--qa-status` for QA validation, `--steer "..."` to redirect a running task without pausing it, and `--review`, `--merge` or `--discard` once a build finishes. Each spec runs in its own isolated git worktree under `.workpilot/worktrees/tasks/<spec>/`, so the project's own base branch stays untouched until merge.

The QA loop alternates a reviewer and a fixer against acceptance criteria, within an iteration budget set by the QA phase's effort (from 3 passes at `none` up to 20 at `ultrathink`, overridable via `WORKPILOT_QA_MAX_ITERATIONS`); a recurring issue escalates to a human via `QA_ESCALATION.md`.

Running tasks can be paused interactively (`Ctrl+C`) or via a `PAUSE` file and steered with a `HUMAN_INPUT.md` file, which WorkPilot archives with a timestamp after it's read. Full environment variable reference lives in `docs/CONFIGURATION.md`.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Security](Security)
