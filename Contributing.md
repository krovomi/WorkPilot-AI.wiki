# Contributing

> 🌍 **English translation is auto-generated on release.** See the [French version](Contributing.fr) for the current complete page.

Development setup, commit conventions, PR rules (target = `develop`), i18n requirements, and testing expectations.

<!-- AUTOGEN:NARRATIVE:START -->
## Contributing

WorkPilot AI is open to contributions under AGPL-3.0: modifying and distributing the code, or running it as a service, requires keeping your changes open source under the same license. Commercial licensing is available for closed-source use cases.

The full workflow — code style, testing requirements, and PR process — lives in [docs/CONTRIBUTING.md](https://github.com/krovomi/WorkPilot-AI/blob/main/docs/CONTRIBUTING.md). A few conventions apply across the whole repository:

| Area | Rule |
|---|---|
| Branches | Cut from `develop`, prefixed `feature/`, `fix/`, `docs/`, `refactor/`, `test/`, `chore/` |
| Commits | Conventional Commits (`type(scope)?: description`) |
| Pull requests | Always target `develop`, never `main` — `main` only receives the release PR |
| One PR, one change | Each PR does one thing, and fills in the PR template (including the security section) |
| User-visible changes | Add a fragment under `changelog.d/` instead of editing `CHANGELOG.md` directly |
| Pinned tooling | ruff `0.15.7`, Biome `2.5.11`, pyright `1.1.408` — a different version produces a diff CI rejects |

Before opening a PR, run the local checks:

```bash
pytest tests/ -q        # backend tests, from the repository root
pnpm test                # frontend tests (Vitest)
pnpm run lint            # Biome
pnpm verify              # full local gate: lint, targeted pytest, typecheck, Vitest
```

Git hooks (`pre-commit`, `commit-msg`, `pre-push`) run a fast subset of these checks automatically and are not meant to be bypassed with `--no-verify` — fix the underlying issue instead. CI replays the full suite across Linux, Windows, and macOS on every pull request.

Security issues should never be filed as public GitHub issues; follow the disclosure process in [docs/SECURITY.md](https://github.com/krovomi/WorkPilot-AI/blob/main/docs/SECURITY.md) instead. For general questions or ideas, use [GitHub Discussions](https://github.com/krovomi/WorkPilot-AI/discussions); for bugs and feature requests, use [GitHub Issues](https://github.com/krovomi/WorkPilot-AI/issues).
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Troubleshooting](Troubleshooting)
