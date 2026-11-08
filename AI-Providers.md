# AI providers

> 🌍 **English narrative is auto-generated on release.** See the [French version](AI-Providers.fr) for the current full descriptions.

WorkPilot AI is multi-provider by design. The table below is regenerated automatically from the provider registry.

<!-- AUTOGEN:PROVIDERS:START -->
| Provider | Auth method | Environment variable |
|----------|-------------|----------------------|
| Anthropic Claude | OAuth / API Key | `ANTHROPIC_API_KEY` |
| OpenAI | OAuth / API Key | `OPENAI_API_KEY` |
| Google Gemini | API Key | `GOOGLE_API_KEY` |
| Grok / xAI | API Key | `XAI_API_KEY` |
| Ollama (local) | Endpoint | `OLLAMA_BASE_URL` |
| Azure OpenAI | API Key + Endpoint | `AZURE_OPENAI_*` |
| GitHub Copilot | OAuth | via UI |
| OpenAI-compatible custom | API Key | via UI |
<!-- AUTOGEN:PROVIDERS:END -->

<!-- AUTOGEN:NARRATIVE:START -->
## AI Providers

WorkPilot AI does not lock you into a single model vendor. Every build phase — planning, coding, QA — can run on the provider of your choice, and you can hot-swap provider, model, or reasoning effort mid-task; the next turn resumes with context replayed.

### Supported providers

| Provider | Auth |
|---|---|
| Anthropic Claude | Claude Code sign-in (OAuth subscription), or an API profile (base URL + token) |
| OpenAI | API key, or signed-in Codex CLI (`OPENAI_AUTH_MODE=codex-cli`) |
| Google Gemini | API key, or Gemini CLI via the Agent Client Protocol |
| Grok / xAI, Mistral, DeepSeek | API key |
| GitHub Copilot | GitHub sign-in |
| Windsurf | API key, or the installed Windsurf IDE's key |
| Local models | Ollama, LM Studio, or llama.cpp — no key needed |
| Agent CLIs | OpenCode, Antigravity, and [pi](https://pi.dev), each with their own sign-in |

The **CLI Tools** sidebar lists every agent CLI (Claude Code, Codex, Copilot, Gemini CLI, Hermes, OpenCode, Antigravity, pi) and installs or updates each in one click through the channel that owns your copy. Meta, AWS, and Cursor can be configured but have no agent client of their own yet — builds on those profiles run on Claude, and the task says so.

### How providers are treated consistently

- **Honest Effort** — each provider receives the effort level on its own scale; the picker and the task log show what the model actually gets, and a provider that refuses a setting just runs without it.
- **Multi-account switching** — register several profiles per provider; WorkPilot automatically switches accounts when one hits a rate limit.
- **Keys stay out of the interface** — once saved, a key shows up masked everywhere. Connection tests run in the app's main process, and changing a profile's base URL requires re-entering its key, since a saved key is only ever sent to the URL it was saved for.
- **GenAI traces** — with one OTLP endpoint, every provider's sessions appear uniformly in Jaeger, Langfuse, or Phoenix (agent spans, model calls, token counts); no prompt or output ever leaves.

What each provider can actually do — subagents, MCP, sandboxing, effort levels — is declared explicitly in `capabilities/providers.yaml`.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Memory system](Memory-System)
