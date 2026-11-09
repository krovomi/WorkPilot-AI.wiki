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

WorkPilot AI lets you pick the engine behind each agent — and change it per task, even mid-task — rather than locking the app to one vendor. What each provider can actually do (tools, sandboxing, standards it speaks) is declared explicitly in `capabilities/providers.yaml`, so capabilities are never assumed.

| Provider | Sign-in |
|----------|---------|
| **Anthropic Claude** | Claude Code sign-in (subscription), or an API profile (base URL + token) |
| **OpenAI** | API key, or the signed-in Codex CLI |
| **Google Gemini** | API key, or Gemini CLI via the Agent Client Protocol |
| **Grok (xAI)**, **Mistral**, **DeepSeek** | API key |
| **GitHub Copilot** | GitHub sign-in (Copilot subscription) |
| **Windsurf** | API key, or the key of the installed Windsurf IDE |
| **Local models** | Ollama, LM Studio or llama.cpp — no key needed |
| **Agent CLIs** | Codex, OpenCode, Antigravity, pi, Hermes — installed and updated in one click from the **CLI Tools** sidebar |

A few notes on how this works in practice:

- **Multiple accounts per provider** can be registered. When one hits its rate limit, the next takes over automatically.
- **Credentials stay protected**: keys are stored in the OS keyring and only ever shown masked — the interface never receives the raw value.
- **Meta, AWS and Cursor** can be configured in settings but have no agent client yet; builds routed to them run on Claude instead, and the task card says so honestly.
- The **first-run wizard** walks through setting up any provider and reports plainly which ones are actually connected.
- Provider, model and reasoning effort are all chosen per task — you can switch engines partway through a build without starting over.

For environment variables, default routing and the full provider registry, see [Configuration](docs/CONFIGURATION.md).
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Memory system](Memory-System)
