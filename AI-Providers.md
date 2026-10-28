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

WorkPilot AI treats the LLM as a swappable engine rather than a fixed dependency. Every agent call runs through a single factory (`create_client()` / `create_agent_client()` in `core/client.py`), and the provider used for any given phase can be changed mid-task — the next turn resumes on the new engine with context replayed. Authentication is scoped to the provider that actually needs it: a Claude OAuth token, for instance, only gates Claude builds, never the others.

| Provider | Auth Method |
|----------|-------------|
| Anthropic Claude | OAuth (subscription) or API key |
| OpenAI | OAuth (subscription) or API key |
| Google Gemini | API key |
| Grok / xAI | API key |
| Ollama | Local endpoint |
| Azure OpenAI | API key + endpoint |
| GitHub Copilot | OAuth (subscription) or API key |
| Custom endpoints | Any OpenAI-compatible API (e.g. z.ai for GLM models) |

A few things shape how providers are actually used:

- **Honest Effort** — each provider receives its reasoning-effort setting on its own scale; the picker and task log report what the model actually gets, and a model that rejects the setting keeps running without it instead of failing the phase.
- **Multi-account switching** — multiple profiles can be registered per provider, and WorkPilot automatically moves to another account when one hits a rate limit.
- **Keys never surface in the UI** — once saved, a key or token is always shown masked, connection tests run in the app's main process, and changing a profile's base URL requires re-entering its key, since a saved key is only ever sent to the URL it was registered for.
- **Observability** — a single OTLP endpoint surfaces every provider's sessions identically in Jaeger, Langfuse, or Phoenix (agent spans, model calls, token counts), without ever exporting prompt or output content; unreported usage is marked "estimated," never shown as zero.
- **Comparison tools** — Arena Mode and Best-of-N let the same task run against different provider/model/effort combinations side by side, with results ranked on measured criteria rather than chosen automatically.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Memory system](Memory-System)
