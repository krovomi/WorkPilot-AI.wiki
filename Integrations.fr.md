# Intégrations

WorkPilot AI se connecte à vos outils habituels pour importer des issues, créer des PRs, notifier votre équipe, et étendre les capacités des agents.

<!-- AUTOGEN:INTEGRATIONS:START -->
| Intégration | Chemin |
|-------------|--------|
| **jev** | [apps/backend/integrations/jev](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/integrations/jev) |
| **linear** | [apps/backend/integrations/linear](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/integrations/linear) |
| **team_bot** | [apps/backend/integrations/team_bot.py](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/integrations/team_bot.py) |
| **windsurf_proxy** | [apps/backend/integrations/windsurf_proxy](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/integrations/windsurf_proxy) |

_Auto-generated from `apps/backend/integrations/` · 4 integrations._
<!-- AUTOGEN:INTEGRATIONS:END -->

---

## 🐙 GitHub

L'intégration GitHub est la plus riche. Configurez-la dans **Paramètres → Intégrations → GitHub**.

### Capacités
| Fonction | Description |
|----------|-------------|
| **Importer les issues** | Récupère les issues ouvertes, filtres par label/assignee/milestone |
| **AI Investigation** | Un agent enquête sur une issue et propose une spec ou un fix |
| **PR Review** | Passage d'une PR par l'agent `pr_reviewer` avec commentaires détaillés |
| **Batch Review Wizard** | Revue en masse de plusieurs PRs en parallèle |
| **PR auto-création** | À la fin d'une tâche, crée la PR avec titre, description, checklist |
| **Auto-triage** | Tri automatique des issues entrantes avec labels et priorité |
| **Duplicate detection** | Détecte les issues doublons via similarité sémantique |

### Authentification
- **OAuth GitHub** (recommandé) — via l'interface
- **Personal Access Token** — scopes nécessaires : `repo`, `workflow`, `read:org`

### Templates de PR
L'agent `pr_template_filler` complète automatiquement vos templates `.github/PULL_REQUEST_TEMPLATE.md`.

---

## 🦊 GitLab

Support complet de **GitLab.com** et **GitLab self-hosted**.

| Fonction | Description |
|----------|-------------|
| **Issues** | Import et synchronisation, catégorisation IA par sévérité |
| **Merge Requests** | Revue et commentaires IA |
| **Pipelines** | Lecture des logs, Self-Healing sur échec |

### Configuration
```bash
# .env-files/.env
GITLAB_TOKEN=glpat_xxxxx
GITLAB_INSTANCE_URL=https://gitlab.example.com   # optionnel, défaut gitlab.com
```

---

## 🔷 Azure DevOps

Intégration pour les **Work Items** et **Pull Requests** Azure.

- Import des work items avec filtres (Epic, Feature, User Story, Bug)
- Synchronisation bidirectionnelle du statut
- Création automatique de PR vers les branches de feature
- Opérations en batch sur plusieurs work items

---

## 🪣 Bitbucket Cloud et plusieurs comptes de forge

**Bitbucket Cloud** est une forge comme les autres pour un projet local : vues des issues et des pull requests, Bitbucket Pipelines dans la boucle de CI, et la PR de la tâche ouverte par le backend. Son jeton est chiffré dans `.workpilot/.env`, masqué à l'interface, et n'est envoyé qu'à api.bitbucket.org. Conception : [bitbucket.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/bitbucket.md).

**Plusieurs comptes par forge** : les comptes GitHub, GitLab, Azure DevOps et Bitbucket sont enregistrés une fois pour l'app, jetons chiffrés dans le processus principal, et chaque projet nomme le sien dans son `.workpilot/.env`. Chaque projet lit ses issues, PR et pipelines dans le dépôt de ses propres remotes git ; un dépôt vide, ou qui n'est aucun des remotes, est signalé avec le bon à un clic. Conception : [forge-accounts.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/forge-accounts.md), [forge-repositories.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/forge-repositories.md).

---

## 📐 Linear

Import **en masse** des tickets Linear avec filtres :
- Par équipe
- Par projet
- Par état (Backlog, Todo, In Progress…)
- Par priorité
- Par assignee

```bash
# .env-files/.env
LINEAR_API_KEY=lin_api_xxxxx
```

Chaque ticket importé devient une tâche du Kanban avec lien bidirectionnel.

---

## 🎫 Jira

**Jira Cloud, Data Center et Server.** Un compte Jira s'enregistre une fois dans Paramètres > Comptes des forges et Jira (un jeton d'API avec son e-mail Atlassian, un jeton d'API à portées, qui passe par la passerelle d'Atlassian, ou un jeton d'accès personnel Data Center) et chaque projet choisit le sien, comme pour les forges ; le jeton reste chiffré sur l'ordinateur et ne sert qu'aux appels Jira.

**Import.** Le panneau Jira à côté du tableau laisse Jira faire la recherche : vos mots, le type et le statut, « Mes tickets », « Sprint en cours », « Non terminés », votre propre JQL et « Charger plus ». Un ticket importé garde ses story points (utilisés par les sprints quand la carte n'a pas d'estimation), son sprint (la carte rejoint le sprint du tableau du même nom, créé « planifié » s'il manque), son épopée et son parent, ses étiquettes et son premier composant ; ses images jointes suivent. Un ticket déjà sur le tableau porte « Importé » et n'est jamais importé deux fois, et « Actualiser depuis Jira » relit le ticket d'une carte sans la changer de colonne.

![Panneau d'import Jira](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/jira-import.png)

**Retour vers Jira.** Quand la PR d'une carte importée de Jira s'ouvre, le ticket reçoit le lien de la PR, un commentaire (désactivable) et le statut choisi, lu dans les workflows du projet Jira ; à la fusion, le statut de fusion. Les agents à qui l'on donne « jira » reçoivent un serveur MCP construit depuis les réglages Jira du projet (le serveur d'Atlassian pour Cloud, mcp-atlassian pour Data Center), en lecture seule sauf si les réglages autorisent les agents à modifier Jira.

**Tickets liés.** Toute tâche du Kanban se lie à la main à un ticket Jira, un work item Azure DevOps ou une issue GitHub ou GitLab : « Lier un ticket » dans le détail de la tâche ou le menu de la carte prend une clé, un numéro ou une adresse, lit le ticket avant de lier, et peut y écrire un commentaire qui nomme la tâche (retiré quand on délie). La carte porte un badge par ticket et la recherche du tableau la retrouve par sa clé.

![Lier un ticket](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/tracker-link.png)

**Serveur d'équipe et téléphone.** Un projet du serveur décrit son Jira une fois (site Cloud, ou hôte Data Center autorisé par `WORKPILOT_JIRA_HOSTS`, clé de projet) ; chaque membre cherche, importe, lie et renvoie l'avancement avec son propre jeton, et les runs du serveur suivent la PR jusque dans Jira. L'app mobile cherche dans Jira, importe jusqu'à 20 tickets à la fois et montre et modifie les tickets liés d'une tâche. Conception : [jira-integration.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/jira-integration.md), [tracker-links.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/tracker-links.md).

---

## 💬 Microsoft Teams

Notifications via **Incoming Webhook** :
- Fin de tâche
- Création de PR
- Alerte de rate limit
- Incident détecté

Configurez l'URL du webhook dans **Paramètres → Intégrations → Teams**.

---

## 🪟 Windsurf

WorkPilot AI intègre le moteur **Windsurf** via le protocole Connect. Utilisations :
- Déléguer certaines tâches à Windsurf Cascade
- Utiliser les fonctionnalités spécifiques de Windsurf (model swap, etc.)

### ⚠️ Notes techniques importantes
- **Connect protocol**, pas gRPC brut (`application/connect+proto` streaming, `application/proto` unary)
- Les **tokens CSRF** depuis `state.vscdb` sont souvent obsolètes — lire depuis l'environnement du process via `psutil`
- Les messages chat ont une **imbrication 3 niveaux** : `intent(f5) → IntentGeneric(f1) → text(f1)`
- Les noms de modèles nécessitent le préfixe `MODEL_` : ex `MODEL_CLAUDE_4_SONNET`
- Flux complet Cascade : `StartCascade → SendUserCascadeMessage → StreamCascadeReactiveUpdates`

Voir les détails techniques dans le code `apps/backend/integrations/windsurf_proxy/`.

---

## 🔌 MCP (Model Context Protocol)

WorkPilot AI inclut une **marketplace MCP** pour étendre les capacités des agents avec des outils externes.

### MCPs pré-intégrés

| MCP | Utilité |
|-----|---------|
| **Chrome DevTools MCP** | 29 outils navigateur (navigation, clic, capture, réseau, émulation) |
| **Electron MCP** | Permet aux agents QA d'interagir avec l'app Electron (`take_screenshot`, `click_by_text`, `fill_input`, `get_page_structure`, `send_keyboard_shortcut`, `eval`) |
| **grepai** | Recherche sémantique de code avec embeddings vectoriels |
| **Marketplace publique** | Dizaines de MCPs communautaires installables en un clic |

### Activer Chrome DevTools MCP
**Via l'UI** : Paramètres du projet → Agent Tools → MCP Servers → toggle « Chrome DevTools »

**Via env** :
```bash
CHROME_DEVTOOLS_MCP_ENABLED=true
CHROME_DEVTOOLS_PORT=9222   # optionnel — pour réutiliser une Chrome existante
```

### Créer un MCP custom
WorkPilot AI permet de **définir et héberger ses propres MCPs** avec authentification locale. Voir la documentation MCP officielle et utiliser le template fourni dans la marketplace.

---

## 🔎 grepai (recherche sémantique)

grepai est un moteur de **recherche de code sémantique** local, utilisé par les agents Insights et Coder.

### Setup
```bash
cd src/connectors/grepai
python test_grepai.py   # test l'intégration
```

### Usage dans les agents
```python
from src.connectors.grepai.client import GrepaiClient

client = GrepaiClient("http://localhost:9000")
results = client.search("user authentication flow", top_k=5)
```

### Features
- Recherche en langage naturel (« où est gérée la session utilisateur ? »)
- Embeddings vectoriels pour la similarité sémantique
- Traçage d'appels via `grepai trace`
- Sortie JSON pour agents
- Fallback sur `grep` classique si indisponible

### Diagnostic
```bash
curl http://localhost:9000/health
# Démarrer si besoin
python src/connectors/grepai/grepai_launcher.py
```

---

## 📊 Observabilité externe

Pour le **Self-Healing** en production, WorkPilot AI se connecte à :

| Fournisseur | Rôle |
|-------------|------|
| **Sentry** | Crashes et erreurs |
| **Datadog** | APM, logs, métriques |
| **PagerDuty** | Alertes d'astreinte |
| **Prometheus / Grafana** | Observabilité custom |

L'agent `incident_proactive_analyzer` lit ces sources, propose et applique des fixes automatiques.

---

## 🧩 Récapitulatif des intégrations

| Catégorie | Outils |
|-----------|--------|
| **Code hosting** | GitHub, GitLab, Azure DevOps |
| **Ticketing** | Linear, Jira, Azure Boards |
| **Chat** | Microsoft Teams (Slack via MCP custom possible) |
| **IDEs** | Windsurf, bientôt VS Code et JetBrains |
| **Observabilité** | Sentry, Datadog, PagerDuty |
| **Outils agent** | Chrome DevTools MCP, Electron MCP, grepai, MCP Marketplace |

---

## Prochaine étape

➡️ [Fournisseurs IA — Claude, OpenAI, Gemini, Grok, Ollama…](AI-Providers.fr)
