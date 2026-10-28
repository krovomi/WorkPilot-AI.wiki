# Troubleshooting

> 🌍 **English translation is auto-generated on release.** See the [French version](Troubleshooting.fr) for the current complete page.

Common issues, diagnostic commands, log locations, and how to open a good bug report.

<!-- AUTOGEN:NARRATIVE:START -->
Common Issues and Fixes

WorkPilot AI's git hooks are deliberately fast: `pre-commit` runs ruff/Biome on staged files plus a blocking secret scan, and `pre-push` runs ruff and Biome, both within tight time budgets. The full suite (pytest, typecheck, Vitest, build on three OSes) only runs in CI, so most real problems surface there rather than locally — rerunning everything on every commit was judged to cost minutes without guaranteeing more.

| Problem area | Typical fix |
|---|---|
| Node.js not found | Reinstall from nodejs.org with "Add to PATH" |
| Native modules broken | `pnpm run rebuild` inside `apps/frontend` |
| Python missing | Install Python 3.12+, add to PATH |
| Claude token expired | Run `claude`, then `/login` |
| Invalid API key | Check the relevant environment variable |
| OAuth problems | Revoke and reauthorize the app |
| Low memory / slow UI | Close unused apps, restart WorkPilot AI |
| Network timeout | Check your internet connection |

**Windows specifics** get the most attention, since the setup there has more failure modes than macOS/Linux: `pywin32` must be installed into *both* independent virtual environments (the repo root `.venv` and `apps/backend/.venv`) — if `import pywintypes` still fails after the postinstall script, recreating the venv from scratch is more reliable than patching it further. `pnpm run dev` intentionally opens a second, elevated console (for an admin-only visual-capture feature); set `WORKPILOT_NO_ELEVATE=1` to skip it, and delete `apps/frontend/.env-files/.env` if it was created by that elevated process and now blocks writes. Smart App Control or WDAC can block freshly installed native npm binaries (`.node` files) during `electron-vite dev` — disable Smart App Control (personal machines) or have IT allow the file (managed machines). PowerShell also rejects `cmd.exe` syntax like `rmdir /s /q`; use `Remove-Item -Recurse -Force` instead. Finally, a corrupted base Python install (not just the venv) shows up as `ModuleNotFoundError: No module named 'pip'` or a persistent `pywintypes` import failure — the fix is a full Python reinstall followed by recreating every project venv.

Escape hatches exist for slow or failing hooks (`PRE_COMMIT_SKIP_TESTS=1`, `--no-verify`, `PRE_PUSH_TIMEOUT_MS`), but per repo policy these are for diagnosis only — a test or security check is never weakened just to get a green run; the root cause is fixed instead.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Roadmap](Roadmap)
