# Contributing

> 🌍 **English translation is auto-generated on release.** See the [French version](Contributing.fr) for the current complete page.

Development setup, commit conventions, PR rules (target = `develop`), i18n requirements, and testing expectations.

<!-- AUTOGEN:NARRATIVE:START -->
## Contributing

WorkPilot AI accepts contributions through pull requests. The authoritative reference is [`docs/CONTRIBUTING.md`](docs/CONTRIBUTING.md); the summary below reflects the rules enforced by the project's tooling and CI.

**Target branch.** Every pull request targets `develop`, never `main` — `main` is the release branch, updated only by the automated release process or, for a hotfix, by maintainers. Branches are cut from `develop` with a prefix matching their purpose: `feature/`, `fix/`, `docs/`, `refactor/`, `test/`, `chore/`.

**Setup.** From the repository root:

```bash
pnpm run install:all     # backend + frontend dependencies
pnpm run dev             # run backend + frontend
```

Requirements: Node.js 22.12+, pnpm, Python 3.12+, Git.

**Before pushing**, run the local gate that mirrors CI:

| Check | Command |
|---|---|
| Backend tests | `pytest tests/ -q` (from repository root) |
| Frontend tests | `pnpm test` |
| Lint | `pnpm run lint` (Biome `2.5.11`) |
| Full local gate | `pnpm verify` |

Git hooks (via Husky) run linting, formatting, a secret scan and targeted tests on commit and push. These checks are never bypassed: no skipped test, no `--no-verify`, no silently widened allowlist.

**Pull request conventions.**
- One PR does one thing, and fills in the pull request template, including its security section.
- A fix that changes user-facing behavior adds an entry to `changelog.d/`, one fragment per PR, rather than editing `CHANGELOG.md` directly.
- Commit messages follow Conventional Commits.
- New code must include tests; a bug fix ships with a regression test.

**Versioning and releases** are automated: the release autopilot computes the version bump (major, minor or patch) from merged pull requests, writes the version's documentation, and merges `develop` into `main` — contributors don't manage version numbers or changelog headers by hand.

**Reporting issues.** Bugs and feature requests go through [GitHub Issues](https://github.com/krovomi/WorkPilot-AI/issues); general questions go to [GitHub Discussions](https://github.com/krovomi/WorkPilot-AI/discussions). Security vulnerabilities are **never** reported as a public issue — follow the disclosure process in [`docs/SECURITY.md`](docs/SECURITY.md).

**License note for contributors.** WorkPilot AI is licensed under AGPL-3.0: contributions become part of a codebase that stays open source even when modified and run as a network service.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Troubleshooting](Troubleshooting)
