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

WorkPilot AI is provider-agnostic: you pick the AI engine per project, per task, or even mid-task, and what each one can do is declared in [`capabilities/providers.yaml`](capabilities/providers.yaml).

| Provider | Sign-in |
|----------|---------|
| **Anthropic Claude** | Claude Code sign-in (subscription), or an API profile (base URL + token) |
| **OpenAI** | API key, or the signed-in Codex CLI |
| **Google Gemini** | API key, or Gemini CLI via the Agent Client Protocol |
| **Grok (xAI)**, **Mistral**, **DeepSeek** | API key |
| **GitHub Copilot** | GitHub sign-in (Copilot subscription) |
| **Windsurf** | API key, or the key of the installed Windsurf IDE |
| **OpenRouter**, **Hugging Face** | API key — hundreds of models behind one gateway, filtered to those that call tools |
| **Azure OpenAI** | Resource endpoint, key, and deployment names (one account per resource) |
| **Local models** | Ollama, LM Studio or llama.cpp — no key needed |
| **Agent CLIs** | Codex, OpenCode, Antigravity, pi, Hermes — installed and updated in one click from the CLI Tools sidebar |

You can register several accounts per provider: multiple keys for any API-key provider, several Claude sign-in profiles, and one sign-in per account for Copilot, Codex CLI and Gemini CLI. Each provider has a switchable default account, each account can carry an optional monthly budget, and a project or even a single Kanban card can pin its own account. On a team server, each member keeps their own accounts.

With automatic failover enabled, a task stopped by a rate limit, a spent quota, a refused key or a lost connection resumes automatically on another account of the same provider, then on the next entry of a failover chain you order yourself, picking up at the exact phase where it stopped. The usage breakdown reports each account's plan as the provider states it (Claude Pro/Max, ChatGPT Plus/Pro, Copilot, or billed by API key). Keys are stored in the OS keyring and only ever shown masked — the interface never receives their actual value.

Meta, AWS and Cursor can be configured but have no agent client yet, so builds assigned to them run on Claude instead, and the task says so clearly.
<!-- AUTOGEN:NARRATIVE:END -->

---

## AI accounts and automatic failover

**Settings → AI accounts** sums up how many providers are connected, which one is the default, whether automatic failover is on and what needs attention. Each provider is a card that says how it signs in (sign-in, CLI, API key, local), whether it answers (a connected provider never tested is tested once, quietly), its usage and the age of its key, with a search and filters (connected, to connect, needs attention).

![AI accounts](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/ai-accounts.png)

The **Auto failover** tab orders a chain of entries: each Claude account, each API profile, and each provider without an account of its own here (Copilot through `gh`, a key in the settings, Ollama, an agent CLI). A task stopped by a rate limit or a lost connection resumes on the next usable entry, through the same path as « Resume with… », at the phase where it stopped; the task's log says from where to where it moved. An entry already tried for that task is skipped for 6 hours, an entry you removed from the chain keeps its place, and a task moves at most 6 times. Design: [provider-failover.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/provider-failover.md).

**Several accounts per provider.** A provider with an API key (OpenAI, Google, Mistral, DeepSeek, Grok, Meta, OpenRouter, Hugging Face, Cursor, Windsurf; AWS as a key pair and region) can hold several keys, encrypted in the app's main process, one of them the default given to tasks; Claude keeps its OAuth profiles, and Copilot, Codex CLI and Gemini CLI get one sign-in folder per account. The provider popover switches the default, each account shows its spend against an optional monthly budget, and a project or a single Kanban card can pin its own account. When a task hits a 401, a 429 or a spent quota, failover first tries the other accounts of the same provider, then the rest of the chain; only the account changes. On a team server, each member keeps their own accounts there. Design: [ai-accounts.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/ai-accounts.md).

**Plan names.** The usage breakdown shows each account's plan as the provider reports it: Claude Pro, Max 5x or Max 20x (read from Claude Code's sign-in), ChatGPT Plus or Pro (Codex CLI), Copilot Free, Pro, Pro+, Business or Enterprise, Windsurf, Cursor. An account billed by API key says « API key · pay as you go »; a provider that does not name its plan shows « Subscription ». Nothing is guessed and no extra network call is made.

## Model gateways: OpenRouter and Hugging Face

OpenRouter and Hugging Face Inference Providers are providers of their own, driven by the OpenAI-compatible client like Mistral, DeepSeek and Grok: one key (`OPENROUTER_API_KEY`, `HUGGINGFACE_API_KEY` or `HF_TOKEN`), hundreds of models. The model list is read live, without a key, and keeps only the models that call tools; price and context window come from the gateway, effort goes through `reasoning.effort`, and the key is tested on the account, never on the list. OpenRouter adds fallbacks, a provider order and a privacy setting; a Hub model can be tried in the cloud before it is picked. GitHub issue triage can compare issues by meaning with Hugging Face embeddings. Design: [gateway-providers.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/gateway-providers.md).

## Azure OpenAI

Azure OpenAI is a provider of its own: in Settings > AI accounts > Azure OpenAI, enter the resource's endpoint, its key and the names of its deployments (an API key cannot list them). « Test » tries the key and the first deployment, and the deployments appear in every model choice. One account per resource: the default one, or the one pinned on a project or a card, serves the tasks, and a key only ever travels to the endpoint it was saved for, so changing the endpoint asks for the key again. Variables: `AZURE_OPENAI_BASE_URL`, `AZURE_OPENAI_API_KEY`, `AZURE_OPENAI_DEPLOYMENTS`. On a team server, each member saves their own Azure OpenAI accounts, from the desktop or the phone. Design: [azure-openai.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/azure-openai.md).

---

➡️ Continue: [Memory system](Memory-System)
