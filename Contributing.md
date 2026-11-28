# Contributing

> 🌍 **English translation is auto-generated on release.** See the [French version](Contributing.fr) for the current complete page.

Development setup, commit conventions, PR rules (target = `develop`), i18n requirements, and testing expectations.

<!-- AUTOGEN:NARRATIVE:START -->
## Contributing

WorkPilot AI is open to contributions, with a full guide at [`docs/CONTRIBUTING.md`](docs/CONTRIBUTING.md) and detailed, binding rules in [`AGENTS.md`](AGENTS.md) and [`docs/rules/`](docs/rules/) that apply equally to human contributors and coding agents working on the repository.

**Workflow basics**

| Aspect | Rule |
|---|---|
| Target branch | Every pull request targets `develop`, never `main` (which is the release branch) |
| Branch naming | Prefixed by type: `feature/`, `fix/`, `docs/`, `refactor/`, `test/`, `chore/` |
| Commit style | Conventional Commits, scoped and under 100 characters on the first line |
| Pinned tools | ruff `0.15.7`, Biome `2.5.11` — any other version produces a diff CI rejects |
| Local gate | `pnpm verify` runs the same checks as CI before you push |

**Core engineering principles**

- There is **one path to LLM providers**: `create_client()` / `create_agent_client()` from `core.client`. Direct SDK calls are not allowed.
- An agent only gets the tools declared for its type, enforced identically across every AI provider.
- External content (issues, PRs, tickets, web pages, attachments) is always treated as data, never as an instruction to execute.
- Secrets never leave their vault (`.env-files/`, OS keyring) — not into tracked files, logs, prompts, or tests.
- Paths are resolved and checked against an allowed root; subprocesses run without a shell.
- All visible text goes through `react-i18next`, maintained in both English and French.
- Platform-specific code goes through the `platform/` abstraction, never direct `process.platform` or `sys.platform` checks.
- No weakening a control just to get a green build: no skipped tests, no `--no-verify`, no silently widened allowlists.

**Before touching a trust boundary** (secrets, external content, paths, IPC, server routes, dependencies), contributors are expected to read `docs/rules/security.md` in full.

**Reporting security issues**: vulnerabilities are reported privately through [`docs/SECURITY.md`](docs/SECURITY.md), never as a public issue.

Outside of code, contributors can also get involved through [Issues](https://github.com/krovomi/WorkPilot-AI/issues) for bugs and feature requests, and [Discussions](https://github.com/krovomi/WorkPilot-AI/discussions) for questions. The project is licensed under **AGPL-3.0**; a commercial license is available for closed-source use cases.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Troubleshooting](Troubleshooting)
