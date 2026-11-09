# Contributing

> 🌍 **English translation is auto-generated on release.** See the [French version](Contributing.fr) for the current complete page.

Development setup, commit conventions, PR rules (target = `develop`), i18n requirements, and testing expectations.

<!-- AUTOGEN:NARRATIVE:START -->
Contributing to WorkPilot AI follows a standard fork-and-PR flow, with a few project-specific guardrails worth knowing before opening a pull request.

## Getting set up

The project is split into a Python backend (`apps/backend/`) and an Electron + React frontend (`apps/frontend/`), with shared connectors in `src/` and a declarative workflow per task type in `workflows/`. Clone the repo, then:

```sh
pnpm install
pnpm run dev
```

Prerequisites are Node.js 22.12+, pnpm, Python 3.12+, and Git. The detailed setup guide, including provider configuration and Windows notes, lives in [docs/INSTALLATION.md](https://github.com/krovomi/WorkPilot-AI/blob/main/docs/INSTALLATION.md).

## Before opening a pull request

| Check | Command |
|---|---|
| Backend tests | `pytest tests/ -q` (from repo root) |
| Frontend tests | `pnpm test` |
| Linting | `pnpm run lint` (Biome) |
| Full local gate | `pnpm verify` |

Pull requests must target the `develop` branch, never `main`. Contributors should not weaken a check to get a green build — no skipped tests, no `--no-verify`, no silently widened allowlists.

## Where to go for details and discussion

- **[docs/CONTRIBUTING.md](https://github.com/krovomi/WorkPilot-AI/blob/main/docs/CONTRIBUTING.md)** — development setup, code style, and the full PR process.
- **[Issues](https://github.com/krovomi/WorkPilot-AI/issues)** — report a bug or request a feature.
- **[Discussions](https://github.com/krovomi/WorkPilot-AI/discussions)** — ask questions.

Security vulnerabilities should **not** be filed as public issues; they follow the private disclosure process in [docs/SECURITY.md](https://github.com/krovomi/WorkPilot-AI/blob/main/docs/SECURITY.md).

The project is licensed under AGPL-3.0: modifications that are distributed, or that run as a service, must also be open source under AGPL-3.0. A commercial license is available for closed-source use cases.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Troubleshooting](Troubleshooting)
