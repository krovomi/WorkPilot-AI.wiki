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

WorkPilot AI's full pipeline — spec → planner → coder → QA reviewer → QA fixer — is also reachable headlessly from `apps/backend/`, which suits CI/CD integration, headless servers, or terminal-first workflows. The desktop app remains the recommended path for most users, since it adds visual task tracking and automatic Python setup; the CLI is the same engine without that layer.

A build starts with a spec, created interactively or from a task description:

```bash
cd apps/backend
python runners/spec_runner.py --interactive
python runners/spec_runner.py --task "Add user authentication with OAuth"
```

The spec runner assesses complexity automatically (or it can be forced) and assigns a phase tier:

| Tier | Phases | When used |
|------|--------|-----------|
| SIMPLE | 3 | 1–2 files, single service |
| STANDARD | 6 | 3–10 files, 1–2 services |
| COMPLEX | 8 | 10+ files, external integrations |

From there, `run.py` drives the autonomous build, review, and merge steps:

```bash
python run.py --spec 001          # autonomous build
python run.py --spec 001 --review # inspect the result
python run.py --spec 001 --merge  # merge into your project
```

QA validation runs automatically once chunks complete: the QA Reviewer checks acceptance criteria, and if issues surface, the QA Fixer applies corrections in a loop. The loop's budget scales with the QA phase's effort setting (3 passes at `none` up to 20 at `ultrathink`), and a recurring issue escalates to a human via `QA_ESCALATION.md` before the budget is exhausted.

Builds run in isolated git worktrees, so a task never touches your main branch directly; a running session can be paused with `Ctrl+C` or a `PAUSE` file, and discarded with `--discard` if unwanted.

For installation steps, environment variables, and the complete command reference, see [docs/CLI-USAGE.md](docs/CLI-USAGE.md).
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Security](Security)
