# Contributing

> 🌍 **English translation is auto-generated on release.** See the [French version](Contributing.fr) for the current complete page.

Development setup, commit conventions, PR rules (target = `develop`), i18n requirements, and testing expectations.

<!-- AUTOGEN:NARRATIVE:START -->
## Contributing

WorkPilot AI accepts contributions through a standard GitHub flow, with the full process documented in [`docs/CONTRIBUTING.md`](docs/CONTRIBUTING.md). A few rules are load-bearing and worth knowing up front:

| Rule | Why it matters |
|---|---|
| PRs target `develop`, never `main` | `main` is the release branch; only `hotfix/*` and `release/*` land there, and only through maintainers |
| Branch prefixes: `feature/`, `fix/`, `docs/`, `refactor/`, `test/`, `chore/` | Keeps intent visible from the branch name alone |
| Conventional Commits (`type(scope)?: description`) | `commit-msg` hook enforces it; first line ≤ 100 chars |
| Pinned tool versions: ruff `0.15.7`, Biome `2.5.11` | Any other version produces a diff CI rejects |
| One PR, one change | Fill in `.github/PULL_REQUEST_TEMPLATE.md`, including the security section and AI-assistance note |

**Local checks before pushing**: `pytest tests/ -v` (backend), `ruff check`/`ruff format --check`, `pnpm test` and `pnpm run typecheck` (frontend, Vitest/tsc), and `pnpm run lint` (Biome). Git hooks under `.husky/` run a fast subset automatically on commit and push — `pre-commit` runs ruff/Biome on staged files plus a blocking secret scan, `pre-push` runs ruff and Biome again. The full suite (`PRE_PUSH_FULL=1 pnpm run test:all`) mirrors CI but isn't required locally since CI replays everything on Linux, Windows, and macOS. Hooks are never bypassed with `--no-verify` to force a merge — a red check gets fixed at the root instead.

**CI gates** (`.github/workflows/`): `ci.yml` runs pytest and the frontend suite across platforms, `lint.yml` checks formatting and lockfile freshness, and `quality-security.yml` runs CodeQL, Bandit, pip-audit, and pnpm audit — none of which are disabled to get a green build.

Security-sensitive contributions should also follow [`docs/rules/security.md`](docs/rules/security.md), and any vulnerability must be reported privately per [`docs/SECURITY.md`](docs/SECURITY.md) rather than through a public issue or PR.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Troubleshooting](Troubleshooting)
