# Advanced features

> 🌍 **English translation is auto-generated on release.** See the [French version](Advanced-Features.fr) for the current complete page.

Mission Control, Arena Mode, Self-Healing, Voice Control, Batch Review Wizard, Multi-repo orchestration.

<!-- AUTOGEN:NARRATIVE:START -->
## Advanced Features

WorkPilot AI's build pipeline goes well beyond a single plan-then-code loop. Large tasks split themselves automatically into small, grouped pull requests, and **stacked tasks** let dependent work queue on top of a parent card. **Best-of-N** builds the same task on two to four engines and keeps the strongest result, calling in an arbiter when the variants disagree. **Multi-repo** changes can run across several repositories, each on the provider, model and effort you choose per task.

Before anything is built, **plan rehearsal** replays the spec's plan against the base branch; after QA, a **red team** agent actively tries to break what was built, and a **migration guard** checks what the task's database migrations would do in production, across every stack. **Goal mode** treats a task as done only when a command you specify exits successfully, and **cross review** has a second AI provider independently check the diff against the spec.

Verification is proof-based, not opinion-based: runtime checks capture videos and compare behavior against the base branch, while hard gates catch invented packages, toothless tests, and unproven claims. Once merged, **PR follow-through** routes red CI checks or review threads back to the fixer — nothing is force-pushed or merged automatically. Every change carries **provenance**: which lines the AI wrote and with which model, a dependency SBOM, and requirement-to-test traceability.

| Capability | What it does |
|---|---|
| Automatic split / stacked tasks | Breaks big tasks into small, dependent PRs |
| Best-of-N | Builds a task on multiple engines, keeps the best |
| Multi-repo | Coordinates changes across several repositories |
| Red team / migration guard | Attacks the build; checks migration safety |
| Goal mode | Done when a command confirms it |
| Cross review | A second AI engine reviews the diff |
| Provenance | Tracks AI-written lines, dependencies, and test coverage |

On top of this, **guardrails as code** enforce a versioned, layered policy that agents cannot bypass — even inside isolated task worktrees — and every tool result is scanned for prompt injection before an agent ever reads it.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Contributing](Contributing)
