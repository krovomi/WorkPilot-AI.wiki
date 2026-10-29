# Troubleshooting

> 🌍 **English translation is auto-generated on release.** See the [French version](Troubleshooting.fr) for the current complete page.

Common issues, diagnostic commands, log locations, and how to open a good bug report.

<!-- AUTOGEN:NARRATIVE:START -->
## Troubleshooting

WorkPilot ships one official place for diagnosing problems: [`docs/architecture/troubleshooting.md`](https://github.com/krovomi/WorkPilot-AI/blob/main/docs/architecture/troubleshooting.md), which documents common issues and points to the exact module or config responsible. Beyond that reference, the README's **Dépannage Courant** section covers the problems people actually hit when installing and running the app.

### Installation and environment

| Symptom | Where to look |
|---|---|
| Node.js not found | Reinstall from nodejs.org with "Add to PATH" |
| Native modules broken | `pnpm run rebuild` inside `apps/frontend` |
| Python missing | Install Python 3.12+ and add it to PATH |
| `pywin32` import errors, broken venv | Windows-specific notes in the README — the project uses **two independent Python venvs** (repo root and `apps/backend`), and both need `pywin32` installed against the venv's own interpreter |
| Corrupted base Python install (`ModuleNotFoundError: No module named 'pip'`) | Full Python reinstall, then recreate both venvs |

### Windows-specific friction

Windows surfaces more pitfalls than macOS/Linux: a UAC-elevated second console on `pnpm run dev` (for an admin-only visual capture feature, can be disabled with `WORKPILOT_NO_ELEVATE=1`), Smart App Control / WDAC blocking freshly-installed native npm binaries (`.node` files), and PowerShell syntax differing from `cmd.exe` (`Remove-Item -Recurse -Force` instead of `rmdir /s /q`).

### Authentication

| Symptom | Fix |
|---|---|
| Expired Claude token | `claude` then `/login` |
| Invalid API key | Check environment variables |
| OAuth issues | Revoke and reauthorize the app |

### Performance

Memory pressure, network timeouts, and UI slowness are addressed with the obvious first steps — close unused apps, check connectivity, restart the app — since WorkPilot does not ship built-in auto-recovery for these.

### Hooks and CI

Git hooks are deliberately fast (seconds, not minutes); the full suite (pytest, typecheck, Vitest) only runs in CI across Linux, Windows, and macOS, or locally via `PRE_PUSH_FULL=1 git push` / `pnpm run test:all`. Skipping checks (`--no-verify`) is never the fix for a red hook or red CI — the underlying issue is meant to be repaired at its source.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Roadmap](Roadmap)
