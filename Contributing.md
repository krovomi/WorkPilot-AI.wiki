# Contributing

> 🌍 **English translation is auto-generated on release.** See the [French version](Contributing.fr) for the current complete page.

Development setup, commit conventions, PR rules (target = `develop`), i18n requirements, and testing expectations.

<!-- AUTOGEN:NARRATIVE:START -->
## Contributing

WorkPilot AI accepts contributions through pull requests against the `develop` branch — never `main`, which is reserved for releases. Start with [docs/CONTRIBUTING.md](docs/CONTRIBUTING.md) for the full setup and workflow.

### Getting set up

From a clone, `pnpm install:all` installs both the Python backend and the Electron/React frontend; `pnpm run dev` runs them together. The backend targets Python 3.12+, the frontend React 19 / TypeScript with Electron, Zustand, Tailwind and Biome.

### Before opening a PR

| Area | Check |
|---|---|
| Backend tests | `pytest tests/ -q` from the repository root |
| Backend lint | `ruff` (pinned at `0.15.7`) |
| Frontend tests | `pnpm test` (Vitest) |
| Frontend lint | `pnpm run lint` (Biome, pinned at `2.5.11`) |
| Full local gate | `pnpm run verify` |

No control is weakened to get a green run: no skipped test, no `--no-verify`, no silently widened allowlist.

### Shape of a contribution

- Commits and PRs follow Conventional Commits.
- A pull request is reviewed, branches are isolated per task, and changes land only through review — the same discipline the project's own agent pipeline applies to itself.
- New versions are published automatically: a release autopilot computes the version bump (major, minor or patch) from merged pull requests, writes the version's documentation, and merges `develop` into `main` — contributors never cut a release by hand.

### Getting help or reporting issues

- **Bugs and feature requests**: [GitHub Issues](https://github.com/krovomi/WorkPilot-AI/issues)
- **Questions**: [GitHub Discussions](https://github.com/krovomi/WorkPilot-AI/discussions)
- **Security vulnerabilities**: follow [docs/SECURITY.md](docs/SECURITY.md) — never a public issue

WorkPilot AI is licensed under AGPL-3.0: free to use, and any modified or service-hosted version must also be open source under the same license. A commercial license is available for closed-source use cases.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Troubleshooting](Troubleshooting)
