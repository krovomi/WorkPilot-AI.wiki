# Agents spécialisés

Au-delà du pipeline principal (Planner / Coder / QA), WorkPilot AI inclut une bibliothèque d'**agents spécialisés** utilisables à la demande, depuis le Kanban, la palette de commandes ou la CLI.

<!-- AUTOGEN:AGENTS:START -->
| Agent | Fichier prompt | Catégorie |
|-------|----------------|-----------|
| `architecture_map_delta` | [apps/backend/prompts/architecture_map_delta.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/architecture_map_delta.md) | Other |
| `architecture_map_repair` | [apps/backend/prompts/architecture_map_repair.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/architecture_map_repair.md) | Other |
| `architecture_reviewer` | [apps/backend/prompts/architecture_reviewer.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/architecture_reviewer.md) | Analysis |
| `architecture_visualizer` | [apps/backend/prompts/architecture_visualizer.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/architecture_visualizer.md) | Analysis |
| `competitor_analysis` | [apps/backend/prompts/competitor_analysis.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/competitor_analysis.md) | Roadmap |
| `complexity_assessor` | [apps/backend/prompts/complexity_assessor.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/complexity_assessor.md) | Pipeline |
| `design_to_code_iteration` | [apps/backend/prompts/design_to_code_iteration.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/design_to_code_iteration.md) | Other |
| `design_to_code_pass_fix` | [apps/backend/prompts/design_to_code_pass_fix.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/design_to_code_pass_fix.md) | Other |
| `followup_planner` | [apps/backend/prompts/followup_planner.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/followup_planner.md) | Followup |
| `ideation_code_improvements` | [apps/backend/prompts/ideation_code_improvements.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/ideation_code_improvements.md) | Ideation |
| `ideation_code_quality` | [apps/backend/prompts/ideation_code_quality.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/ideation_code_quality.md) | Ideation |
| `ideation_documentation` | [apps/backend/prompts/ideation_documentation.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/ideation_documentation.md) | Ideation |
| `ideation_performance` | [apps/backend/prompts/ideation_performance.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/ideation_performance.md) | Ideation |
| `ideation_security` | [apps/backend/prompts/ideation_security.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/ideation_security.md) | Ideation |
| `ideation_ui_ux` | [apps/backend/prompts/ideation_ui_ux.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/ideation_ui_ux.md) | Ideation |
| `incident_cicd_analyzer` | [apps/backend/prompts/incident_cicd_analyzer.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/incident_cicd_analyzer.md) | Self-Healing |
| `incident_proactive_analyzer` | [apps/backend/prompts/incident_proactive_analyzer.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/incident_proactive_analyzer.md) | Self-Healing |
| `incident_production_responder` | [apps/backend/prompts/incident_production_responder.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/incident_production_responder.md) | Self-Healing |
| `insight_extractor` | [apps/backend/prompts/insight_extractor.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/insight_extractor.md) | Analysis |
| `learning_analyzer` | [apps/backend/prompts/learning_analyzer.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/learning_analyzer.md) | Analysis |
| `planner` | [apps/backend/prompts/planner.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/planner.md) | Pipeline |
| `qa_fixer` | [apps/backend/prompts/qa_fixer.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/qa_fixer.md) | Pipeline |
| `qa_reviewer` | [apps/backend/prompts/qa_reviewer.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/qa_reviewer.md) | Pipeline |
| `qa_reviewer_light` | [apps/backend/prompts/qa_reviewer_light.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/qa_reviewer_light.md) | Other |
| `qa_reviewer_targeted` | [apps/backend/prompts/qa_reviewer_targeted.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/qa_reviewer_targeted.md) | Other |
| `red_team` | [apps/backend/prompts/red_team.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/red_team.md) | Other |
| `roadmap_discovery` | [apps/backend/prompts/roadmap_discovery.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/roadmap_discovery.md) | Roadmap |
| `roadmap_features` | [apps/backend/prompts/roadmap_features.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/roadmap_features.md) | Roadmap |
| `spec_critic` | [apps/backend/prompts/spec_critic.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/spec_critic.md) | Other |
| `spec_quick` | [apps/backend/prompts/spec_quick.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/spec_quick.md) | Other |
| `spec_researcher` | [apps/backend/prompts/spec_researcher.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/spec_researcher.md) | Other |
| `spec_writer` | [apps/backend/prompts/spec_writer.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/spec_writer.md) | Other |
| `validation_fixer` | [apps/backend/prompts/validation_fixer.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/validation_fixer.md) | Other |
| `issue_triager` | [apps/backend/prompts/github/issue_triager.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/github/issue_triager.md) | GitHub |
| `pr_ai_triage` | [apps/backend/prompts/github/pr_ai_triage.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/github/pr_ai_triage.md) | GitHub |
| `pr_codebase_fit_agent` | [apps/backend/prompts/github/pr_codebase_fit_agent.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/github/pr_codebase_fit_agent.md) | GitHub |
| `pr_finding_validator` | [apps/backend/prompts/github/pr_finding_validator.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/github/pr_finding_validator.md) | GitHub |
| `pr_followup` | [apps/backend/prompts/github/pr_followup.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/github/pr_followup.md) | GitHub |
| `pr_followup_comment_agent` | [apps/backend/prompts/github/pr_followup_comment_agent.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/github/pr_followup_comment_agent.md) | GitHub |
| `pr_followup_newcode_agent` | [apps/backend/prompts/github/pr_followup_newcode_agent.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/github/pr_followup_newcode_agent.md) | GitHub |
| `pr_followup_orchestrator` | [apps/backend/prompts/github/pr_followup_orchestrator.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/github/pr_followup_orchestrator.md) | GitHub |
| `pr_followup_resolution_agent` | [apps/backend/prompts/github/pr_followup_resolution_agent.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/github/pr_followup_resolution_agent.md) | GitHub |
| `pr_logic_agent` | [apps/backend/prompts/github/pr_logic_agent.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/github/pr_logic_agent.md) | GitHub |
| `pr_parallel_orchestrator` | [apps/backend/prompts/github/pr_parallel_orchestrator.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/github/pr_parallel_orchestrator.md) | GitHub |
| `pr_quality_agent` | [apps/backend/prompts/github/pr_quality_agent.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/github/pr_quality_agent.md) | GitHub |
| `pr_reviewer` | [apps/backend/prompts/github/pr_reviewer.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/github/pr_reviewer.md) | GitHub |
| `pr_security_agent` | [apps/backend/prompts/github/pr_security_agent.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/github/pr_security_agent.md) | GitHub |
| `pr_structural` | [apps/backend/prompts/github/pr_structural.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/github/pr_structural.md) | GitHub |
| `pr_template_filler` | [apps/backend/prompts/github/pr_template_filler.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/apps/backend/prompts/github/pr_template_filler.md) | GitHub |

_Auto-generated from `apps/backend/prompts/` · 49 agents._
<!-- AUTOGEN:AGENTS:END -->

---

## 🧪 Test Generator

**Prompt** : `prompts/ideation_code_quality.md` + skills de test

### Rôle
Générer automatiquement des tests **unitaires** et **d'intégration** pour un fichier, un module ou une classe existant.

### Ce qu'il fait
- Analyse le code cible et ses dépendances
- Identifie les **cas limites** (null, undefined, valeurs négatives, erreurs réseau…)
- Choisit le **framework de test** adapté au projet (pytest, vitest, jest…)
- Génère les tests avec couverture des chemins critiques
- Exécute les tests et itère jusqu'à ce qu'ils passent

### Déclencheurs
- Bouton **« Generate Tests »** sur un fichier dans l'explorateur
- Commande palette : `Generate tests for selected file`

---

## 🔨 Refactorer

**Prompt** : dérivé de `coder.md` avec skill dédié

### Rôle
Transformer du code **sans changer son comportement** : extraction de fonctions, remplacement de patterns, modernisation syntaxique.

### Ce qu'il fait
- Détecte les **patterns problématiques** (code dupliqué, complexité, anti-patterns)
- Propose une refacto avant d'appliquer
- Applique changement par changement avec **tests intermédiaires**
- Garantit que les tests existants continuent à passer
- Met à jour les appelants et la documentation

### Exemples d'usage
- Extraire une classe vers un module séparé
- Convertir des callbacks en `async/await`
- Migrer des `class` React en hooks fonctionnels
- Remplacer un ORM par un autre

---

## 🔄 Migration Agent

**Prompt** : `prompts/code_migration.md` + `breaking_change_detector.md`

### Rôle
Migrer un projet d'une version/framework à une autre **en gérant les breaking changes**.

### Ce qu'il fait
1. Détecte la version source et cible
2. Charge la base de connaissances des breaking changes (changelog officiel, RFC…)
3. Génère un **plan de migration phasé**
4. Applique les changements par ordre de dépendance
5. Met à jour les configurations (tsconfig, eslint, package.json…)
6. Lance les tests après chaque phase

### Cas typiques
- React 17 → 18 → 19
- Node 18 → 22
- Django 4 → 5
- Webpack → Vite
- Enzyme → React Testing Library

La page **Migration de code** (Boîte à outils) montre le plan avant toute modification : stack détectée, cible, risque, phases et étapes ; « Créer la tâche Kanban » le confie à une tâche qui migre dans un worktree isolé.

---

## 🔬 REA : ce qu'un build livré expose

[REA](https://github.com/morluto/rea) (npm `rea-agents`) lit un build sans le lancer. WorkPilot en épingle une version (installée en un clic depuis **Outils CLI**) et n'exécute que ses lectures statiques, sans shell ni identifiants.

- **Porte « Exposition de l'artefact »** — après la QA, REA lit la sortie de build laissée par la tâche (bundle Electron ou Tauri, APK, build web et ses source maps, dossier `publish` .NET, jar, wheel, exécutable Rust…) et signale ce qu'elle expose. Par défaut elle prévient ; en `strict`, ou quand le workflow déclare la porte dure `artifact-exposure`, un check exposé au seuil renvoie la tâche au fixer. Le Release Train passe par la même étape `exposure` avant de déployer chaque service.
- **API publique .NET gardée pendant une migration** — après la QA d'une tâche .NET, chaque bibliothèque touchée est construite avant et après la tâche dans des copies jetables et REA compare les deux assemblies : un membre public retiré, rendu interne, renommé ou dont la signature change est signalé. La porte bloque pendant une migration .NET préparée par WorkPilot, ou quand le workflow déclare `public-api-stable`.
- Ce que REA n'a pas pu trancher ne bloque jamais, et une vérification qui n'a pas pu tourner n'est jamais comptée comme réussie. Conception : [rea.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/rea.md).

---

## 🪟 WinDev, WebDev et WinDev Mobile

Un projet sauvegardé au format texte (option Git, version 25 et plus) reçoit les skills `wlangage` et `windev-text-format`, et chaque agent du Kanban sait qu'il ne modifie que le code WLangage, jamais les propriétés que seul l'éditeur produit ni les fichiers binaires ; ce que seul l'éditeur sait faire devient une étape « À faire dans l'éditeur WinDev ». Une porte de la QA compare chaque fichier WinDev changé à sa version d'avant la tâche et renvoie au fixer tout ce que seul l'éditeur sait écrire (binaire modifié, contrôle ou élément inventé, `procedure_id` en double, fichier qui ne se lit plus). Le WLangage est coloré dans la vue des diffs et peut être traduit vers les autres langages ; un projet au format natif est signalé au lieu d'être deviné, et la compilation et les tests restent à lancer dans WinDev. Conception : [windev.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/windev.md).

---

## 📚 Documenter

**Prompt** : `prompts/documentation_agent.md`

### Rôle
Produire et maintenir la documentation à jour : README, docs API, docs d'architecture, commentaires.

### Ce qu'il fait
- Génère un README structuré à partir du code
- Documente les endpoints API (OpenAPI, JSDoc, docstrings Python)
- Crée des diagrammes (Mermaid) pour les flux complexes
- Détecte les docs **obsolètes** (code changé mais pas la doc)
- Peut opérer sur un fichier, un module, ou tout le projet

---

## 🎨 Design-to-Code

**Rôle** : convertir un **mockup UI** ou une capture d'écran en code React / HTML.

### Ce qu'il fait
- Analyse l'image (IA multimodale)
- Identifie composants et hiérarchie
- Génère du JSX/TSX idiomatique
- Applique le framework CSS du projet (Tailwind, CSS Modules, styled-components…)
- Propose une décomposition en sous-composants

---

## 🚀 Pipeline Generator

**Rôle** : générer des **fichiers CI/CD** adaptés au projet.

Stacks supportées :
- **GitHub Actions** (`.github/workflows/*.yml`)
- **GitLab CI** (`.gitlab-ci.yml`)
- **Azure Pipelines**
- **CircleCI**

Détecte automatiquement : framework, manager de packages, outils de test, de build, de release.

---

## 🧠 Memory Manager

**Prompt** : lié à `integrations/graphiti/`

### Rôle
Gérer la **base de connaissances Graphiti** : indexation, nettoyage, requêtage.

### Ce qu'il fait
- Indexe les décisions prises dans les specs précédentes
- Construit un graphe sémantique des entités du projet (fichiers, classes, concepts)
- Répond à des questions transverses : « Quelle convention utilise-t-on pour X ? »
- Oublie automatiquement les informations obsolètes

👉 Plus de détails : [Système de mémoire](Memory-System.fr)

---

## 🕵️ Browser Agent

**Prompt** : `prompts/browser_agent.md`

### Rôle
**Pilotage autonome d'un navigateur** pour :
- Tests E2E
- Régressions visuelles
- Scraping de documentation
- QA manuel automatisé

### Tech
- Chrome DevTools Protocol via **chrome-devtools-mcp** (29 outils)
- Navigation, clic, saisie, scripts, captures, réseau, émulation mobile

---

## 🩺 Self-Healing Agents

Trois agents spécialisés dans la **réponse aux incidents** :

### `incident_cicd_analyzer`
Analyse les échecs de CI/CD, propose et applique un fix, relance la pipeline.

### `incident_proactive_analyzer`
Surveille les alertes (Sentry, Datadog, PagerDuty) et propose des corrections **avant** qu'un humain ne soit paginé.

### `incident_production_responder`
En cas d'incident critique, coordonne un **rollback** ou une **correction d'urgence** avec PR prioritaire.

---

## 💡 Agents d'Ideation

Analyse proactive du codebase pour produire des suggestions :

| Agent | Domaine |
|-------|---------|
| `ideation_performance` | Bottlenecks, optimisations |
| `ideation_security` | OWASP Top 10, vulnérabilités |
| `ideation_code_quality` | Duplication, complexité, lisibilité |
| `ideation_code_improvements` | Idiomes modernes, patterns |
| `ideation_documentation` | Lacunes de doc |
| `ideation_ui_ux` | Accessibilité, ergonomie |

Chaque suggestion peut être **convertie en tâche** d'un clic depuis le panneau Ideation.

---

## 🔍 Agents d'Analyse

| Agent | Rôle |
|-------|------|
| `architecture_reviewer` | Revue de l'architecture globale |
| `architecture_visualizer` | Graphes de dépendances, diagrammes |
| `performance_profiler` | Identification de hotspots |
| `insight_extractor` | Extraction d'insights depuis logs/code |
| `learning_analyzer` | Apprentissage à partir des sessions passées |

---

## 🗺 Agents Roadmap

- `roadmap_discovery` — explore le projet et propose des axes stratégiques
- `roadmap_features` — décompose un axe en features priorisées
- `competitor_analysis` — compare au marché/concurrents

---

## 🐙 Agents GitHub (22 spécialisés)

WorkPilot AI inclut **22 agents GitHub** dédiés (`prompts/github/`) :

| Catégorie | Exemples |
|-----------|----------|
| **Issues** | `issue_analyzer`, `issue_triager`, `duplicate_detector` |
| **PR Review** | `pr_reviewer`, `pr_orchestrator`, `pr_parallel_orchestrator`, `pr_fixer` |
| **Validation** | `pr_finding_validator`, `pr_codebase_fit_agent` |
| **Templates** | `pr_template_filler`, `pr_ai_triage` |

Ils alimentent les vues **Issues**, **PR Review** et **Batch Review Wizard**.

---

## 🔁 Followup & Intent

- `followup_planner` — planifie les tâches de suivi après une feature
- `intent_templates` — templates d'intents réutilisables
- `multi_repo_planner` — orchestration multi-repos

---

## 🎮 Arena Mode

Permet de **comparer plusieurs modèles IA** côte à côte sur la même tâche.

- Lance la même spec sur Claude Opus, Claude Sonnet, GPT-4, Gemini Pro, Grok…
- Affiche les résultats en parallèle
- Permet de **voter** pour le meilleur
- Accumule des statistiques pour orienter vos futurs choix de modèle

---

## 🎙 Assistant vocal

**Ctrl+Shift+Espace** ouvre un panneau qui écoute, de partout dans l'app (1.3.4) :
- « Crée-moi une tâche pour ajouter un export CSV » (créée après confirmation)
- « Ouvre la fonctionnalité qui me permet de dessiner une architecture »
- « Ouvre les paramètres »

Transcription locale (Whisper) ; commandes simples sans modèle, les autres par le modèle choisi
dans Paramètres → Agent. Détail dans [Personnalisation](Customization.fr).

---

## Prochaine étape

➡️ [Intégrations — GitHub, GitLab, Linear, Jira, Azure DevOps, Windsurf, MCP](Integrations)
