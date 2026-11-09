# Troubleshooting

> 🌍 **English translation is auto-generated on release.** See the [French version](Troubleshooting.fr) for the current complete page.

Common issues, diagnostic commands, log locations, and how to open a good bug report.

<!-- AUTOGEN:NARRATIVE:START -->
## Common issues and where to look

WorkPilot AI centralizes troubleshooting guidance in a few dedicated places rather than scattering fixes across the codebase.

- **Installation and setup**: step-by-step install, provider setup, and Windows-specific notes (including troubleshooting) live in `docs/INSTALLATION.md`.
- **Recurring problems**: `docs/architecture/troubleshooting.md` documents common problems and points to where to investigate them in the codebase.
- **CI failures**: a red CI run should be fixed at the root cause — no skipped, disabled, or quarantined tests, and no empty commits just to retrigger a run.

## Build and QA stalls

If a build pauses mid-task, use `Ctrl+C` once to pause and add instructions, or twice to exit immediately. From the CLI, the file-based equivalent is creating a `PAUSE` file in the spec directory and writing guidance to `HUMAN_INPUT.md` — only a human can write that file, and WorkPilot archives it with a timestamp once consumed. A running task can also be redirected without pausing it via `--steer`.

During QA validation, an issue that keeps recurring across fix passes escalates to a human by writing `QA_ESCALATION.md` before the iteration budget (set by the QA phase's effort level) runs out; feedback from a person then opens a new budget.

## Platform-specific caveats

| Symptom | Cause / fix |
|---|---|
| Garbled text or file errors on Windows | Windows does not default to UTF-8; code must open files with explicit `encoding="utf-8"` |
| iOS build fails or hangs | iOS can only be built on macOS; this is reported as non-verifiable rather than retried |
| Hook or lint failure blocks a commit/push | Fix the underlying issue rather than bypassing with `--no-verify` or skip flags; these exist for local iteration only, never to push a weakened check |

## Reporting a vulnerability

Security issues must never be filed as a public GitHub issue. Follow the process in `docs/SECURITY.md`, which also lists supported versions.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Roadmap](Roadmap)
