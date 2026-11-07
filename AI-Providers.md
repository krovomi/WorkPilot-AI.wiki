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

WorkPilot AI connects to a model provider at the account level and lets each task hot-swap its engine mid-run, with context replayed on the new provider. Supported providers:

| Provider | Auth | Notes |
|---|---|---|
| Anthropic Claude | OAuth (subscription) or API key | Native subagent support (`agents=` + `Agent` tool) |
| OpenAI | OAuth (subscription) or API key | |
| Google Gemini | API key | |
| Grok / xAI | API key | |
| Ollama | Local endpoint | |
| Azure OpenAI | API key + endpoint | |
| GitHub Copilot | OAuth (subscription) or API key | |
| Custom endpoints | API key + base URL | Any OpenAI-compatible API (e.g. z.ai for GLM models) |

**Multi-account switching.** You can register several profiles per provider; when one hits a rate limit, WorkPilot automatically switches to an available account.

**Honest effort.** Each provider receives the effort level on its own scale (Claude, OpenAI/Codex, Gemini, Grok, DeepSeek, Mistral, Copilot, Ollama, pi, Antigravity). The effort picker and task log show what the model actually received, and a model that refuses the requested setting keeps running without it instead of failing the phase.

**Subagent delegation.** How a session gets its specialist roster (code reviewer, test runner, architecture analyst, etc.) depends on the provider: Claude uses the SDK's native `Agent` tool; Copilot, OpenAI, Gemini, Ollama/LM Studio, Mistral, DeepSeek, Grok, and Windsurf emulate it through a `delegate` tool that spawns a scoped child session; CLI-based providers (Codex, OpenCode, Antigravity, pi) bring their own tools and receive no roster at all.

**Credential handling.** A saved key or token is shown masked everywhere in the interface after it's entered, and connection tests run in the app's main process rather than the renderer. Changing a profile's base URL requires re-entering its key — a saved key is only ever sent to the URL it was originally saved for.

**Observability.** Configuring a single OTLP endpoint gives every provider's sessions the same tracing shape (agent spans, model calls with token counts, tool calls) in tools like Jaeger, Langfuse, or Phoenix, without exposing prompts or outputs. A provider that doesn't report usage is marked "estimated" rather than counted as zero.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Memory system](Memory-System)
