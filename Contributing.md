# Contributing

> 🌍 **English translation is auto-generated on release.** See the [French version](Contributing.fr) for the current complete page.

Development setup, commit conventions, PR rules (target = `develop`), i18n requirements, and testing expectations.

<!-- AUTOGEN:NARRATIVE:START -->
## Contributing

WorkPilot AI welcomes contributions. The full guide lives in [docs/CONTRIBUTING.md](docs/CONTRIBUTING.md); this section covers the essentials.

### Getting set up

The project combines an Electron/React frontend with a Python backend, so the usual setup pulls in both:

```sh
git clone https://github.com/krovomi/WorkPilot-AI.git
cd WorkPilot-AI
pnpm install
pnpm run dev
```

Requirements: Node.js 22.12+, pnpm, Python 3.12+, and Git. `pnpm run install:all` installs backend and frontend dependencies together.

### Where to send a pull request

| Target | Who |
|---|---|
| `develop` | All contributor pull requests |
| `main` | Maintainers only, for releases |

Pull requests are never opened against `main` — it's reserved for release merges.

Releases are automatic: the release autopilot (`release-autopilot.yml`) opens `release/vX.Y.Z` → `main` once `develop` has been quiet for 2 hours (at most one version a day) and merges it with a merge commit when green. The version level comes from your PR title (`feat:` → minor, `fix:` → patch, `feat!:` or a `BREAKING CHANGE:` footer → major) and from your `changelog.d/` fragment; a `semver:major|minor|patch|none` label overrides it. Details: [`docs/RELEASE.md`](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/RELEASE.md).

### Before opening a PR

Run the local verification gate to match what CI checks:

```sh
pytest tests/ -q      # backend tests, from the repository root
pnpm test             # frontend tests (Vitest)
pnpm run lint         # Biome
pnpm verify           # full local gate before pushing
```

Tooling versions are pinned: ruff `0.15.7` and Biome `2.5.11`. No test should be skipped and no verification check weakened just to get a green build.

### Getting help or discussing ideas

- **Bugs and feature requests**: open an [issue](https://github.com/krovomi/WorkPilot-AI/issues)
- **Questions and discussion**: use [GitHub Discussions](https://github.com/krovomi/WorkPilot-AI/discussions)
- **Security vulnerabilities**: report privately per [docs/SECURITY.md](docs/SECURITY.md) — never in a public issue

WorkPilot AI is licensed under AGPL-3.0: contributions, and any modified version distributed or run as a service, must remain open source under the same license.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Troubleshooting](Troubleshooting)
