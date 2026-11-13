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

WorkPilot AI is provider-agnostic: every task can run on a different AI engine, and the provider, model and effort level can be changed per task — even mid-task. What each provider is capable of is declared centrally in `capabilities/providers.yaml`, so the app always knows which features a given engine can support.

| Provider | Sign-in |
|----------|---------|
| **Anthropic Claude** | Claude Code sign-in (subscription), or an API profile (base URL + token) |
| **OpenAI** | API key, or the signed-in Codex CLI |
| **Google Gemini** | API key, or Gemini CLI via the Agent Client Protocol |
| **Grok (xAI)**, **Mistral**, **DeepSeek** | API key |
| **GitHub Copilot** | GitHub sign-in (Copilot subscription) |
| **Windsurf** | API key, or the key of the installed Windsurf IDE |
| **Local models** | Ollama, LM Studio or llama.cpp — no key needed |
| **Agent CLIs** | Codex, OpenCode, Antigravity, pi, Hermes — installed and updated in one click from the CLI Tools sidebar |

Multiple accounts can be registered per provider; when one hits its rate limit, the app automatically switches to the next. Credentials are stored in the OS keyring and only ever shown masked — the interface never receives the actual key value.

Meta, AWS and Cursor can be configured in Settings but have no agent client yet: tasks assigned to them fall back to running on Claude, and the task card says so explicitly.

Beyond single-provider runs, the app supports **Best-of-N** (building a task 2–4 times on different engines and keeping the best result, with an arbiter when variants disagree), **cross review** (a second engine reviews the first's diff against the spec), and comparison tools like **Arena**, **Bounty Board** and **Repo bench** for measuring providers against each other on real or past tasks.

A first-run wizard walks through setting up any provider and reports honestly which ones are actually connected. Full configuration details, variables and defaults live in `docs/CONFIGURATION.md`.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Memory system](Memory-System)
