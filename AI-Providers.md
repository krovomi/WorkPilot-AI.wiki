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

WorkPilot AI is provider-agnostic: a task's provider, model, and effort level can be set per phase and hot-swapped mid-task, with context replayed on the new engine for the next turn. Authentication is handled per provider rather than globally — only a Claude build requires the Claude OAuth token, so a task configured for another provider is never blocked by it.

| Provider | Auth Method |
|----------|-------------|
| **Anthropic Claude** | OAuth (subscription) or API key |
| **OpenAI** | OAuth (subscription) or API key |
| **Google Gemini** | API key |
| **Grok / xAI** | API key |
| **Ollama** | Local endpoint |
| **Azure OpenAI** | API key + endpoint |
| **GitHub Copilot** | OAuth (subscription) or API key |
| **Custom endpoints** | Any OpenAI-compatible API (e.g. z.ai for GLM models) |

Beyond these, CLI-based agents that speak the Agent Client Protocol (Gemini CLI first) and other CLIs such as Codex, OpenCode, Antigravity, and pi can also run tasks, each bringing its own tool rights.

**Honest effort** — each provider receives the requested reasoning effort translated to its own scale; the picker and task log show what the model actually got, and a provider that rejects the setting simply continues the phase without it rather than failing.

**Multi-account switching** — multiple profiles can be registered per provider, and WorkPilot automatically switches to another account when one hits a rate limit.

**Credential handling** — keys and tokens never reach the renderer in plain form: once saved, they display masked everywhere, and connection tests run in Electron's main process. Changing a profile's base URL requires re-entering its key, since a saved key is only ever sent to the URL it was saved against.

**Observability** — every provider's sessions can be exported as GenAI traces (OTLP) to tools like Jaeger, Langfuse, or Phoenix, showing agent spans, model calls, and token counts without ever including prompt or output content.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Memory system](Memory-System)
