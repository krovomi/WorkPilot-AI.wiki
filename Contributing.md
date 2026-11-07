# Contributing

> 🌍 **English translation is auto-generated on release.** See the [French version](Contributing.fr) for the current complete page.

Development setup, commit conventions, PR rules (target = `develop`), i18n requirements, and testing expectations.

<!-- AUTOGEN:NARRATIVE:START -->
## Contributing

WorkPilot AI is open to contributions; the full process lives in [docs/CONTRIBUTING.md](docs/CONTRIBUTING.md), covering code style, testing requirements, and the PR workflow in detail. A few project-wide rules apply before any change ships.

### Where to send a PR

Every pull request targets **`develop`**, never `main` — `main` is reserved for releases, merged only from `develop` → `main` (or, exceptionally, a `hotfix/*` branch) by maintainers. Branches are created from `develop` with a type prefix (`feature/`, `fix/`, `docs/`, `refactor/`, `test/`, `chore/`), and commits follow Conventional Commits (`type(scope)?: description`).

### Tooling versions

Pinned tool versions are enforced in CI — a mismatched local version produces a diff CI will reject:

| Tool | Version |
|------|---------|
| ruff | `0.15.7` |
| Biome | `2.5.11` |
| pyright | `1.1.408` |

### Verifying before you push

```bash
pnpm run install:all     # backend + frontend dependencies
pytest tests/ -q         # backend tests, from the repo root
pnpm test                # frontend tests (Vitest)
pnpm run lint            # Biome
pnpm verify              # full local gate before pushing
```

Git hooks (`.husky/`) run fast checks on commit and push; the full suite (pytest, typecheck, Vitest) runs in CI across Linux, Windows, and macOS. Hooks and CI checks are never weakened to get a green run — no skipped test, no `--no-verify`, no silently widened allowlist.

### Reporting a vulnerability

Security issues are never filed as public issues or PRs — see [docs/SECURITY.md](docs/SECURITY.md) for the private reporting process, and [docs/rules/security.md](docs/rules/security.md) for the security rules contributors and coding agents must follow.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Troubleshooting](Troubleshooting)
