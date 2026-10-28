# Troubleshooting

> 🌍 **English translation is auto-generated on release.** See the [French version](Troubleshooting.fr) for the current complete page.

Common issues, diagnostic commands, log locations, and how to open a good bug report.

<!-- AUTOGEN:NARRATIVE:START -->
## Troubleshooting

WorkPilot AI ships with a troubleshooting section covering both installation issues and common runtime problems, with Windows receiving by far the most detailed treatment since it has the most setup pitfalls.

**Windows-specific issues** are documented in depth, all encountered and resolved in real conditions:

| Issue | Cause | Fix |
|---|---|---|
| `pywin32` import fails | Must be installed separately in **two** independent venvs (repo root and `apps/backend/.venv`) | Install in both; if `import pywintypes` still fails after postinstall, delete and recreate the venv rather than patching |
| Second elevated (UAC) console on `pnpm run dev` | Intentional — needed for an admin-only visual capture feature | Set `WORKPILOT_NO_ELEVATE=1` to skip it |
| `.env` write fails with `PermissionError` | A previous elevated run left the file owned by Administrators | Delete `apps/frontend/.env-files/.env` to let it regenerate |
| `Application Control policy has blocked this file` on a `.node` binary | Smart App Control / WDAC blocking an unrecognized native npm binary | Disable Smart App Control (personal PC) or get IT to allowlist it (corporate PC) |
| `ModuleNotFoundError: No module named 'pip'` | Corrupted base Python install | Fully reinstall Python, then recreate all venvs |

**General issues** covered include missing Node.js/Python (reinstall with PATH configured), native module errors (`pnpm run rebuild` in `apps/frontend`), expired Claude tokens or invalid API keys (`claude` → `/login`, or check env vars), and performance problems (memory, network timeouts, UI slowness).

For pre-push/CI friction, the git hooks are deliberately fast (lint + staged-file tests only); the full suite (`pytest`, typecheck, Vitest) only runs via `PRE_PUSH_FULL=1 git push` or `pnpm run test:all`, mirroring what CI runs across all three OSes.

A dedicated design-rationale file, [`docs/architecture/troubleshooting.md`](docs/architecture/troubleshooting.md), tracks common problems and where to look in the codebase, complementing the step-by-step fixes in the README.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Roadmap](Roadmap)
