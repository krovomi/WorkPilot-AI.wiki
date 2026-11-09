# Advanced features

> 🌍 **English translation is auto-generated on release.** See the [French version](Advanced-Features.fr) for the current complete page.

Mission Control, Arena Mode, Self-Healing, Voice Control, Batch Review Wizard, Multi-repo orchestration.

<!-- AUTOGEN:NARRATIVE:START -->
Beyond the core plan → code → QA → review pipeline, WorkPilot AI offers a set of advanced capabilities for teams that need more control, more proof, or more scale.

**Build strategies**
- **Automatic split**: oversized plans break into small, grouped pull requests, stacked when they depend on each other.
- **Best-of-N**: build the same task 2–4 times on different engines and pick the best result; nothing merges automatically.
- **Multi-repo**: a single change can span several repositories, one real Kanban card per repo, sequenced by dependency order.
- **Goal mode**: a task is "done" when a command you choose exits successfully (e.g. `dotnet test`), with protected paths and a spend/pass cap.
- **Cross review**: a second AI provider re-reads the diff against the spec and must agree before the pull request proceeds.

**Proof and trust**
- **Runtime verification**: the changed app is actually started and driven, with video proof and a comparison against the base branch.
- **Hard gates**: invented dependencies, toothless tests and formal correctness checks all block a green result.
- **Provenance**: which lines were AI-written (and by which model), an SBOM of added packages, and requirement-to-test traceability.

**Orchestration and benchmarking**

| Feature | Purpose |
|---|---|
| Mission Control | Run several agents on one goal at once |
| Agent terminals | Up to 12 parallel worktree sessions, driven by hand |
| Arena / Bounty Board | Compare real competing engines on cost and quality |
| Repo bench | Replay your own past tasks to measure engines objectively |

**Memory and knowledge**
A shared Obsidian-backed memory vault lets every agent — across sessions and providers — read and write lessons; a learning loop feeds insights from each build back into future specs, plans, code and QA. Provider-agnostic **skills** packs extend what agents know how to do.

These features sit on top of, and never bypass, the same pull-request review and git-worktree isolation guarantees that govern every other task.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Contributing](Contributing)
