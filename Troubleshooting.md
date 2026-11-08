# Troubleshooting

> 🌍 **English translation is auto-generated on release.** See the [French version](Troubleshooting.fr) for the current complete page.

Common issues, diagnostic commands, log locations, and how to open a good bug report.

<!-- AUTOGEN:NARRATIVE:START -->
## Troubleshooting

WorkPilot AI's troubleshooting guidance is split across the README's installation section and `docs/architecture/troubleshooting.md`, with Windows getting by far the most detailed coverage since it has the most moving parts: two independent Python virtual environments, UAC elevation, and OS-level application control.

### Windows-specific pitfalls

| Symptom | Cause | Fix |
|---|---|---|
| `pywin32` import fails despite a "successful" install | Only one of the two venvs (root `.venv` and `apps/backend/.venv`) was patched, or the `.pth` file wasn't processed | Reinstall `pywin32` and run its postinstall script against **both** venvs; if it still fails, delete and recreate the venv from scratch |
| `pnpm run dev` opens a second elevated console | Intentional — a visual-capture feature needs admin rights on Windows | Set `WORKPILOT_NO_ELEVATE=1` if you don't need it; packaged builds run `asInvoker` (no elevation) by default |
| `PermissionError` writing `apps/frontend/.env-files/.env` | File was created by a previous elevated run and carries an integrity label | Delete the file so it regenerates cleanly |
| `electron-vite dev` fails with "Application Control policy has blocked this file" | Smart App Control / WDAC blocking an unrecognized native `.node` binary | Disable Smart App Control (personal PC, requires reboot, not easily reversible) or get IT to allow it (managed PC) |
| `ModuleNotFoundError: No module named 'pip'` or "Ignoring invalid distribution ~ip" | Corrupted base Python install, not just the venv | Fully uninstall and reinstall Python, then recreate every venv in the project |
| PowerShell `ParameterBindingException` on `rmdir /s /q` | Using `cmd.exe` syntax in PowerShell | Use `Remove-Item -Recurse -Force` instead |

### General checks

- **Node/Python not found**: reinstall with "Add to PATH" checked; verify with `node --version` (needs ≥22.12) and `python --version` (needs 3.12+).
- **Native modules broken**: `pnpm run rebuild` in `apps/frontend`.
- **Backend not responding**: confirm it's up with `curl http://127.0.0.1:9000/health`.
- **Auth issues**: an expired Claude token is fixed with `claude` → `/login`; invalid API keys should be checked against the environment variables listed in `docs/CONFIGURATION.md`.
- **Performance**: close unused apps for memory pressure, check network connectivity for timeouts, restart the app for UI slowness.

For anything not covered above, the authoritative reference is `docs/architecture/troubleshooting.md`, which documents where to look for common issues beyond what's summarized in the README.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Roadmap](Roadmap)
