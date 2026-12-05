# Fournisseurs IA

WorkPilot AI est **multi-fournisseurs** : vous pouvez utiliser Claude, OpenAI, Google Gemini, Grok, Ollama (local), Azure OpenAI, GitHub Copilot, ou n'importe quel endpoint compatible OpenAI. Vous pouvez aussi **enregistrer plusieurs profils** par fournisseur.

---

## 🎯 Fournisseurs supportés

<!-- AUTOGEN:PROVIDERS:START -->
| Fournisseur | Authentification | Variable d'environnement |
|-------------|------------------|-------------------------|
| Anthropic Claude | OAuth / API Key | `ANTHROPIC_API_KEY` |
| OpenAI | OAuth / API Key | `OPENAI_API_KEY` |
| Google Gemini | API Key | `GOOGLE_API_KEY` |
| Grok / xAI | API Key | `XAI_API_KEY` |
| Ollama (local) | Endpoint | `OLLAMA_BASE_URL` |
| Azure OpenAI | API Key + Endpoint | `AZURE_OPENAI_*` |
| GitHub Copilot | OAuth | via UI |
| OpenAI-compatible custom | API Key | via UI |
<!-- AUTOGEN:PROVIDERS:END -->

---

## 🔑 Méthodes d'authentification

### OAuth (abonnement — recommandé)

Pour Claude, OpenAI et Copilot, si vous avez un abonnement, vous pouvez vous authentifier via OAuth :

#### Claude
```bash
claude
# Tapez : /login
# Le navigateur s'ouvre et vous validez
```
Le token est stocké dans le trousseau OS (Keychain macOS / Credential Manager Windows / libsecret Linux).

#### Ou via le CLI
```bash
claude setup-token
# Copiez le token et ajoutez-le dans .env-files/.env
# CLAUDE_CODE_OAUTH_TOKEN=...
```

### API Keys

Pour les fournisseurs sans OAuth (ou si vous préférez) :

```bash
# .env-files/.env
ANTHROPIC_API_KEY=sk-ant-xxx
OPENAI_API_KEY=sk-xxx
GOOGLE_API_KEY=xxx
XAI_API_KEY=xxx
OLLAMA_BASE_URL=http://localhost:11434
AZURE_OPENAI_API_KEY=xxx
AZURE_OPENAI_ENDPOINT=https://xxx.openai.azure.com
```

---

## 👥 Multi-profils & bascule automatique

C'est une des fonctionnalités les plus appréciées : **enregistrer plusieurs comptes** (même fournisseur ou fournisseurs différents) et laisser WorkPilot AI **basculer automatiquement** quand un compte atteint sa limite ou perd sa connexion.

### La page Comptes IA
**Paramètres → Comptes IA** dit combien de providers sont connectés, lequel est par défaut, si le basculement automatique est actif et ce qui demande attention. Chaque provider est une carte qui dit comment il se connecte (connexion, CLI, clé d'API, local), s'il répond (un provider connecté jamais testé l'est une fois, discrètement), son usage et l'âge de sa clé, avec une recherche et des filtres (connectés, à connecter, à vérifier).

![Comptes IA](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/ai-accounts.png)

### Comment la bascule fonctionne
L'onglet **Basculement auto** ordonne une chaîne : chaque compte Claude, chaque profil API, et chaque provider sans compte à lui ici (Copilot par `gh`, une clé dans les réglages, Ollama, un CLI d'agent). Une tâche arrêtée par une limite ou une connexion perdue reprend sur l'entrée utilisable suivante, par le même chemin que « Reprendre avec… », à la phase où elle s'est arrêtée ; le journal de la tâche dit d'où vers où elle est passée. Une entrée déjà essayée pour cette tâche est sautée pendant 6 heures, une entrée retirée de la chaîne garde sa place, et une tâche change au plus 6 fois. Conception : [provider-failover.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/provider-failover.md).

### Plusieurs comptes par provider
Un provider à clé d'API (OpenAI, Google, Mistral, DeepSeek, Grok, Meta, OpenRouter, Hugging Face, Cursor, Windsurf ; AWS en paire de clés et région) peut garder plusieurs clés, chiffrées dans le processus principal de l'app, dont une par défaut donnée aux tâches ; Claude garde ses profils OAuth, et Copilot, Codex CLI et Gemini CLI ont un dossier de connexion par compte. La popin du provider change le compte par défaut, chaque compte montre sa dépense face à un budget mensuel facultatif, et un projet ou une seule carte Kanban peut épingler son propre compte. Quand une tâche reçoit un 401, un 429 ou un quota épuisé, la bascule essaie d'abord les autres comptes du même provider, puis le reste de la chaîne ; seul le compte change. Sur un serveur d'équipe, chaque membre y garde ses propres comptes. Conception : [ai-accounts.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/ai-accounts.md).

### Nom du forfait
La répartition de l'utilisation affiche le forfait de chaque compte tel que le fournisseur l'indique : Claude Pro, Max 5x ou Max 20x (lu dans la connexion de Claude Code), ChatGPT Plus ou Pro (Codex CLI), Copilot Free, Pro, Pro+, Business ou Enterprise, Windsurf, Cursor. Un compte facturé par clé d'API dit « Clé API · à l'usage » ; un fournisseur qui ne nomme pas son forfait affiche « Abonnement ». Rien n'est deviné et aucun appel réseau n'est ajouté.

### Stockage sécurisé
- **macOS** : Keychain
- **Windows** : Credential Manager
- **Linux** : libsecret / kwallet
- Les tokens OAuth sont **automatiquement rafraîchis** par `token-refresh.ts`

---

## 🎛 Configuration par phase

Vous pouvez assigner **un modèle différent à chaque type d'agent** pour optimiser coût/qualité.

### Via l'UI
Paramètres du projet → **Modèles par phase** :
- `spec` — création de spec
- `planning` — planificateur
- `coding` — coder
- `qa_review` — revue QA
- `qa_fix` — correction QA

### Exemples de stratégies

**Stratégie économique**
| Phase | Modèle |
|-------|--------|
| Spec | Claude Haiku |
| Planning | Claude Sonnet |
| Coding | Claude Sonnet |
| QA Review | Claude Haiku |
| QA Fix | Claude Haiku |

**Stratégie qualité max**
| Phase | Modèle |
|-------|--------|
| Spec | Claude Opus |
| Planning | Claude Opus |
| Coding | Claude Opus |
| QA Review | Claude Opus |
| QA Fix | Claude Sonnet |

**Stratégie mixte (recommandée)**
| Phase | Modèle |
|-------|--------|
| Spec | Claude Sonnet |
| Planning | Claude Opus |
| Coding | Claude Sonnet |
| QA Review | Claude Sonnet |
| QA Fix | Claude Sonnet |

---

## 🧠 Budget de réflexion (`max_thinking_tokens`)

Claude 4+ supporte une phase de **réflexion interne** avant la réponse. WorkPilot AI permet de **budgetiser** ce thinking par phase :

| Phase | Budget typique |
|-------|----------------|
| Correction simple | 1 000 – 3 000 tokens |
| Coding | 5 000 – 10 000 tokens |
| Planning complexe | 10 000 – 20 000 tokens |
| Migration multi-module | 20 000 – 32 000 tokens |

Plus le budget est grand, meilleure est la qualité — mais le coût augmente.

---

## 🦙 Ollama — exécution locale

Utile pour :
- Confidentialité maximale (pas de données envoyées vers le cloud)
- Prototypage sans coût
- Offline

### Setup
1. Installez [Ollama](https://ollama.com)
2. Téléchargez un modèle : `ollama pull llama3.1:70b`
3. Configurez :
```bash
OLLAMA_BASE_URL=http://localhost:11434
```
4. Dans WorkPilot AI, créez un profil Ollama et pointez vers le modèle

> ⚠️ La qualité des modèles locaux est généralement inférieure aux modèles cloud de pointe. Ollama est idéal pour des tâches simples ou pour expérimenter.

---

## 🌐 Passerelles de modèles : OpenRouter et Hugging Face

OpenRouter et Hugging Face Inference Providers sont des providers à part entière, menés par le client compatible OpenAI comme Mistral, DeepSeek et Grok : une clé (`OPENROUTER_API_KEY`, `HUGGINGFACE_API_KEY` ou `HF_TOKEN`), des centaines de modèles. La liste des modèles est lue en direct, sans clé, et ne garde que ceux qui appellent des outils ; le prix et la fenêtre de contexte viennent de la passerelle, l'effort passe par `reasoning.effort`, et la clé est testée sur le compte, jamais sur la liste. OpenRouter ajoute des modèles de repli, un ordre des fournisseurs et un réglage de confidentialité ; un modèle du Hub peut être essayé dans le cloud avant d'être choisi. Le tri des issues GitHub peut comparer les issues par le sens avec des embeddings Hugging Face. Conception : [gateway-providers.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/gateway-providers.md).

---

## ☁️ Azure OpenAI

Azure OpenAI est un provider à part entière : dans Paramètres > Comptes IA > Azure OpenAI, saisir l'endpoint de la ressource, sa clé et les noms de ses déploiements (une clé d'API ne peut pas les lister). « Tester » essaie la clé et le premier déploiement, et les déploiements apparaissent dans tous les choix de modèles. Un compte par ressource : celui par défaut, ou celui épinglé sur un projet ou une carte, sert aux tâches, et une clé ne part que vers l'endpoint pour lequel elle a été saisie ; changer l'endpoint redemande la clé. Variables : `AZURE_OPENAI_BASE_URL`, `AZURE_OPENAI_API_KEY`, `AZURE_OPENAI_DEPLOYMENTS`. Sur un serveur d'équipe, chaque membre enregistre ses propres comptes Azure OpenAI, depuis le bureau ou le téléphone. Conception : [azure-openai.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/azure-openai.md).

---

## 🔌 Endpoint custom OpenAI-compatible

Vous pouvez utiliser **n'importe quel service** qui expose une API compatible OpenAI :
- **z.ai** — modèles GLM
- **Together.ai**
- **Fireworks.ai**
- **DeepInfra**
- **Groq**
- Vos propres serveurs self-hosted

Dans **Ajouter un profil**, choisissez « Custom OpenAI-compatible » et renseignez :
- Base URL (ex : `https://api.z.ai/v1`)
- API Key
- Modèle par défaut

---

## 📊 Monitoring de consommation

**Analytics Dashboard** suit en temps réel :
- Tokens par profil / modèle / projet
- Coût cumulé (estimé selon les tarifs publiés)
- Taux de réussite des tâches
- Temps d'exécution moyen

**Rate Limit Monitor** affiche :
- Usage courant / plafond pour chaque profil
- Temps avant reset
- Alertes proactives (seuils configurables)

**Cost Estimator** (avant de lancer une tâche) :
- Estimation de coût par fournisseur
- Comparaison inter-fournisseurs
- Alertes si dépassement de budget

---

## 🎮 Arena Mode — comparer des modèles

L'**Arena** permet de lancer la **même spec** sur plusieurs modèles en parallèle pour comparer :
- Claude Opus vs Sonnet vs Haiku
- Claude vs GPT-4 vs Gemini
- Modèle cloud vs Ollama local

Les résultats sont affichés côte à côte avec métriques (temps, tokens, qualité perçue). Vous votez pour le meilleur — les votes enrichissent une base d'apprentissage qui vous guide pour les choix futurs.

---

## 🔐 Claude Agent SDK

**Règle interne** : toutes les interactions IA passent par le **Claude Agent SDK** (`claude-agent-sdk`). Cela garantit :
- Journalisation uniforme (workflow logger)
- Hooks de sécurité (sandbox, allowlist)
- Gestion des MCPs homogène
- Gestion d'erreurs et de reprises centralisée

Ne jamais utiliser `anthropic.Anthropic()` directement ; toujours passer par `create_client()` de `core.client`.

---

## Prochaine étape

➡️ [Système de mémoire — Graphiti et persistance](Memory-System.fr)
