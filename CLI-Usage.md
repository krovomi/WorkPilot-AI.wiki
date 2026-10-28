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

Alongside the Electron desktop app, WorkPilot AI ships a headless Python CLI for terminal workflows, headless servers, and CI/CD integration. The desktop UI remains the recommended path for most users — it handles Python environment setup automatically and gives visual task tracking — but every stage of the pipeline is also reachable from `apps/backend/`.

### Core commands

| Step | Command |
|------|---------|
| Create a spec | `python runners/spec_runner.py --interactive` (or `--task "..."`) |
| Run an autonomous build | `python run.py --spec 001` |
| Review the result | `python run.py --spec 001 --review` |
| Merge into the main branch | `python run.py --spec 001 --merge` |

Specs are automatically assessed for complexity (SIMPLE, STANDARD, COMPLEX), which determines how many phases the pipeline runs. Builds execute in isolated Git worktrees, so nothing touches the main branch until an explicit merge.

### QA validation

After implementation, the QA Reviewer checks acceptance criteria and, on failure, the QA Fixer applies corrections in a loop. The loop runs within a pass budget tied to the QA phase's effort level (3 passes at `none` up to 20 at `ultrathink`, overridable via `WORKPILOT_QA_MAX_ITERATIONS`), escalating to a human via `QA_ESCALATION.md` if an issue keeps recurring before the budget is exhausted.

### Interactive controls

A running build can be paused (`Ctrl+C` once) or stopped (`Ctrl+C` twice), or paused via a `PAUSE` file with optional steering instructions in `HUMAN_INPUT.md`.

### Configuration

Setup requires Python, Claude Code CLI, and a `.env-files/.env` populated with a `CLAUDE_CODE_OAUTH_TOKEN` (from `claude setup-token`) plus optional settings like `AUTO_BUILD_MODEL`, integration keys (Linear, GitLab), and the shared memory brain's `BRAIN_ENABLED` / `WORKPILOT_BRAIN_DIR`.

Full reference: [docs/CLI-USAGE.md](docs/CLI-USAGE.md).
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Security](Security)
