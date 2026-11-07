# Troubleshooting

> 🌍 **English translation is auto-generated on release.** See the [French version](Troubleshooting.fr) for the current complete page.

Common issues, diagnostic commands, log locations, and how to open a good bug report.

<!-- AUTOGEN:NARRATIVE:START -->
## Troubleshooting

WorkPilot AI ships troubleshooting guidance in two places: a general reference in the README and a detailed Windows-specific walkthrough, since the Windows setup has more edge cases than macOS/Linux.

### Installation issues

| Problem | Fix |
|---|---|
| Node.js not found | Reinstall from nodejs.org with "Add to PATH" |
| Native modules broken | Run `pnpm run rebuild` inside `apps/frontend` |
| Python missing | Install Python 3.12+ and add it to PATH |

### Windows-specific pitfalls

The backend uses **two independent Python virtual environments** — one at the repo root and one under `apps/backend/.venv` — and `pywin32` must be installed and post-installed in **both**. If `import pywintypes` still fails after running the postinstall script, the fix is to delete and recreate the venv from scratch rather than patching it further; if the problem persists even after a clean venv, the base Python installation itself is likely corrupted (often from an interrupted `pip` upgrade) and should be reinstalled entirely.

Other recurring Windows issues: `pnpm run dev` opens a second elevated (UAC) console by design, for an admin-only visual capture feature — this can be disabled with `WORKPILOT_NO_ELEVATE=1`; a `.env` file created by a prior elevated run can block later non-admin writes (`PermissionError`) and should simply be deleted so it regenerates; Smart App Control or a WDAC policy can block freshly installed native npm binaries (`.node` files), surfaced as `Error: An Application Control policy has blocked this file`; and `cmd.exe` commands like `rmdir /s /q` don't work in PowerShell and should be replaced with `Remove-Item -Recurse -Force`.

### Authentication and performance

| Category | Common fixes |
|---|---|
| Claude token expired | `claude` then `/login` |
| Invalid API key | Check environment variables |
| OAuth problems | Revoke and reauthorize the app |
| Insufficient memory | Close unused applications |
| Network timeout | Check your internet connection |
| Slow UI | Restart the application |

A verification endpoint is also available to confirm the backend is responding: `curl http://127.0.0.1:9000`.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Roadmap](Roadmap)
