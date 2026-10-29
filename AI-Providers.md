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

WorkPilot AI is provider-agnostic: a task's provider, model, and reasoning effort can be set per phase, and switched mid-task — the next turn resumes on the new engine with context replayed. Every LLM call inside the backend goes through a single client factory (`core.client.create_client()` / `create_agent_client()`), so hooks, tool rights, and effort resolution are consistent no matter which provider is behind a build.

| Provider | Auth Method |
|---|---|
| Anthropic Claude | OAuth (subscription) or API key |
| OpenAI | OAuth (subscription) or API key |
| Google Gemini | API key |
| Grok / xAI | API key |
| Ollama | Local endpoint |
| Azure OpenAI | API key + endpoint |
| GitHub Copilot | OAuth (subscription) or API key |
| Custom endpoints | Any OpenAI-compatible API (e.g. z.ai for GLM models) |

**Honest effort.** Each provider receives the requested reasoning effort on its own scale (Claude, OpenAI/Codex, Gemini, Grok, DeepSeek, Mistral, Copilot, Ollama, pi, Antigravity); the picker and task log show what the model actually received, and a model that refuses the setting continues the phase without it rather than failing.

**Multi-account switching.** Multiple profiles can be registered per provider, and WorkPilot automatically switches to an available account when one hits a rate limit.

**Keys stay out of the interface.** Once saved, a key or token is shown masked everywhere in the UI; connection tests run in the app's main process, never the renderer. Changing a profile's base URL requires re-entering its key, since a saved key is only ever sent to the URL it was saved for.

**Observability.** With a single OTLP endpoint configured, every provider's sessions appear uniformly in Jaeger, Langfuse, or Phoenix as agent spans, model calls with token counts, and tool calls — never prompt or output content. A provider that doesn't report usage is marked "estimated," never silently counted as zero.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Memory system](Memory-System)
