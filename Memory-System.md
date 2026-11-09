# Memory system (Graphiti)

> 🌍 **English translation is auto-generated on release.** See the [French version](Memory-System.fr) for the current complete page.

WorkPilot AI uses **Graphiti**, a semantic graph memory system, to retain knowledge across sessions. Agents no longer need to re-discover your project on each task.

<!-- AUTOGEN:NARRATIVE:START -->
Memory System

WorkPilot AI gives its agents one shared, persistent memory instead of per-session context: an Obsidian vault plus a `graph.json`, exposed to agents through an MCP server and a `mem-search` tool. This "brain" lets every agent — regardless of session or AI provider — read and write the same accumulated knowledge about a project, rather than starting from scratch each time.

A learning loop analyzes each completed build using a model from whichever provider is active, extracting lessons that feed back into the pipeline at every stage: the spec, the plan, the generated code, and QA. In practice, this means a lesson learned during one task (a tricky edge case, a convention the codebase expects, a past mistake) can influence how a future task is specified, planned, coded, and reviewed.

Memory also feeds the **historical context** phase of spec creation: when generating a new spec, the backend reads the shared brain for relevant project history, unless memory is disabled.

| Aspect | Detail |
|---|---|
| Storage | Obsidian vault + `graph.json`, default location `~/.workpilot/brain` (configurable via `WORKPILOT_BRAIN_DIR`) |
| Access | MCP server, `mem-search` tool |
| Scope | Shared across sessions and across AI providers |
| Feeds into | Spec, planning, coding, QA (via the learning loop) |
| Toggle | `BRAIN_ENABLED=false` turns memory off entirely (on by default) |

Memory works alongside **provider-agnostic skills packs**, which carry reusable procedures rather than accumulated project knowledge, and alongside **Insights**, which answers ad-hoc questions about the codebase by citing files and lines. The memory system itself is normatively documented as the project's single memory mechanism — no second store is meant to exist alongside it.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Architecture](Architecture)
