# Interface utilisateur

Visite guidée de l'application de bureau WorkPilot AI.

---

## 🗂 Les vues principales

Le menu latéral donne accès à toutes les fonctionnalités. Voici les plus importantes pour un nouvel utilisateur :

| Vue | Utilité |
|-----|---------|
| **Kanban Board** | Gestion visuelle des tâches, de la spec à la fusion |
| **Agent Terminals** | Terminaux IA parallèles pour travailler en binôme |
| **Mission Control** | Supervision multi-agents style NASA |
| **Insights** | Chat IA pour explorer votre codebase |
| **Ideation** | Découverte de bugs, optimisations, vulnérabilités |
| **Roadmap** | Planification de fonctionnalités assistée par IA |
| **Architecture Visualizer** | Graphes de dépendances et de modules |
| **Changelog** | Notes de version générées automatiquement |
| **Analytics** | Coût, consommation, temps d'exécution |
| **Migration de code** | Migrations de framework, de version et de langage, planifiées ici et appliquées par une tâche Kanban |
| **Formula Lab** | Estimation coût/succès par Fournisseur × Modèle × Effort |
| **Agent Coach** | Conseils coût/modèle basés sur l'usage réel |
| **Carbon Profiler** | Empreinte énergie/carbone des exécutions |
| **Agent Debugger / Replay** | Points d'arrêt live + rejeu pas-à-pas des sessions |
| **Settings** | Fournisseurs IA, intégrations, préférences |

Depuis la 1.3.4, les vues qui se recoupent sont regroupées en **hubs à onglets** (historique des
agents, coûts et estimation, outils MCP, contexte du projet, impact et historique Git, docs et
dérive, dette et refactoring, arène) : aucune vue n'est retirée, une vue ouverte par la palette de
commandes ou une notification s'ouvre dans son hub, sur son onglet. Sur un serveur d'équipe,
l'[app mobile](Advanced-Features.fr#-app-mobile-ios-et-android) suit le même Kanban depuis
iPhone et Android.

Le menu vous appartient : glissez une page sur un autre espace du rail, réordonnez les épingles de « Mon menu », ou passez par **Personnaliser le menu** (monter, descendre, déplacer vers un espace, déplacer l'espace) à la souris comme au clavier ; **Rétablir l'ordre d'origine** garde vos épingles et vos pages masquées. Glissez le bord droit du menu pour l'élargir ou le rétrécir (de 240 à 480 px, double-clic pour revenir à la largeur par défaut, Tab puis les flèches au clavier). Sur un serveur d'équipe, le menu arrangé vous suit sur chacun de vos postes.

![Personnaliser le menu](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/menu-customize.png)

Depuis la 1.4.0, tous les modules et toutes les pages de paramètres partagent **une seule charte UI**, reprise de « Visuel vers Code » : un en-tête avec son groupe en kicker, des onglets en pastilles avec compteurs, des cartes à rail coloré, une barre de commande en bas avec un seul bouton principal, dans tous les thèmes et les deux langues.

---

## 📋 Kanban Board

![Kanban](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/kanban.png)

### Colonnes types

| Colonne | Rôle |
|---------|------|
| **Planification** | Tâches créées, spec et plan en cours d'écriture ou en attente d'approbation |
| **File d'attente** | Prêtes à démarrer, en attente d'un agent libre |
| **En cours** | Pipeline multi-agents en cours |
| **Revue IA** | QA et passe de revue indépendante |
| **Revue humaine** | Résultats prêts pour votre revue |
| **Terminé** | Fusionné ou PR créée |
| **Échec** | Tâches finies sur une erreur ou une revue en échec, avec la raison |
| **Abandonnée** | Tâches mises de côté, avec la raison (doublon, ne sera pas fait, PR fermée sans fusion…) ; on la reprend pour y retravailler |
| **Build rouge** | Visible quand la CI du projet a tourné sur une branche de tâche : un run rouge y déplace la carte et lance une réparation automatique, jusqu'à trois fois |

La barre d'outils tient sur une ligne dès 1 280 px de large : rafraîchir, recherche, filtres, vues enregistrées et commande rapide. Son menu « ⋯ » contient **Multi-dépôts** (un changement sur plusieurs dépôts, une carte par dépôt) et **Purger** (libère la place prise par les worktrees des cartes terminées), chacun avec une phrase qui dit à quoi il sert. Tant qu'une tâche tourne, le bouton rouge **Arrêter tous les agents** au pied du rail (Ctrl+Maj+.) met en pause chaque tâche en cours.

### Tâches découpées

Une tâche trop grosse pour une petite PR se découpe d'elle-même après la planification en cartes « Partie k/N » (voir [Fonctionnalités avancées](Advanced-Features.fr)). Les parties d'une même tâche partagent une couleur et une marque écrite ; un clic sur la marque n'affiche que ce groupe, et la pastille de la barre d'outils réaffiche tout.

![Détail d'une tâche](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/task-detail.png)

### Tableau agile (comme Jira)

- **Bloquée** : on marque une tâche avec ce qui la bloque ; elle reste dans sa colonne avec un bandeau rouge, et dans son propre couloir quand les couloirs sont actifs.
- **Sprints** (« Sprints » dans la barre d'outils) : planifier, démarrer, clôturer (les tâches non finies sont reportées). Les points viennent de Smart Estimation et restent l'unité du sprint ; une durée n'apparaît qu'en fourchette sourcée (voir Règle des temps). ([sprints](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/kanban-sprints.md))
- **Couloirs** : couper le tableau par sprint, sous-projet, priorité, type, source ou tâche parente ; glisser une tâche dans un autre couloir change ce champ. ([couloirs](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/kanban-swimlanes.md))
- **Tableau, Liste, Frise** : la bascule à côté de « Sprints ». La liste se trie sur chaque colonne ; la frise trace chaque tâche de son début à sa fin (ou à aujourd'hui), les sprints en tête. Les vues enregistrées gardent l'affichage. ([liste](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/kanban-list-view.md), [frise](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/kanban-timeline.md))
- **Rapports** : burndown, vélocité, flux cumulé, temps de cycle, débit et fins non abouties, mesurés sur l'historique des statuts. ([rapports](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/kanban-reports.md))
- **Étiquettes et filtres rapides** : « Étiquettes… » dans le menu d'une tâche ; Bloquées, Modifiées cette semaine et, sur un serveur d'équipe, Mes tâches. Paramètres → Affichage peut archiver les tâches terminées après 7, 14 ou 30 jours. ([étiquettes](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/kanban-labels.md), [archivage auto](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/kanban-auto-archive.md))

![Couloirs par sprint](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/kanban-lanes.png)

![Vue liste](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/kanban-list.png)

![Frise](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/kanban-timeline.png)

![Rapports](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/kanban-reports.png)

### Planifier un sprint

« Planifier » sur un sprint ouvre le backlog et le sprint côte à côte.

- **Jauge de capacité** : les points du sprint face à la vélocité des 3 derniers sprints clôturés, avec leurs barres à côté. Une équipe moins disponible ce sprint règle sa disponibilité en %. Un premier sprint, encore sans historique, vise 20 points. La bascule « Points / Temps » montre le sprint en temps : les trois fourchettes additionnées (en probabilités, pas borne à borne), le temps gagné et la part des fourchettes passées qui ont tenu.
- **Déplacer les tâches** : les glisser d'un côté à l'autre (les tâches cochées partent ensemble), ou appuyer sur → / ← sur un titre ; « Annuler » ou Ctrl+Z reprend le dernier déplacement. Le backlog a des filtres rapides (urgentes, bugs, non estimées), et « Estimer » lance Smart Estimation sur une tâche sans points.
- **Côté sprint**, une tâche reportée du sprint précédent le dit, et une tâche qui attend une tâche restée au backlog affiche « Attend… » avec « L'ajouter aussi ». Un sprint planifié démarre depuis la vue.
- **Proposer le sprint** (sur le bandeau du sprint et dans la vue Planifier) : les règles classent le backlog (priorité, bugs, ce qu'une tâche débloque, but du sprint, âge), puis le modèle du provider choisi compose le sprint jusqu'à sa capacité et donne une raison pour chaque tâche, dans la langue de l'app. Ce qu'une tâche attend entre avant elle, et les meilleures tâches qui ne tiennent pas sont montrées sous la ligne. Quatre variantes : Équilibré, Plus prudent (80 % de la capacité), Bugs d'abord, Autour du but. Quand le sprint n'a pas de but, un but est suggéré. Rien ne bouge avant « Ajouter N tâches », qui s'annule. Sans modèle, les règles proposent seules.
- **Confidentialité** : le modèle ne lit que le titre d'une tâche, le début de sa description, sa priorité, son type, ses points, ses étiquettes et ses dépendances, jamais qui travaille dessus.

Conception : [kanban-sprints.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/kanban-sprints.md), [sprint-proposal.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/sprint-proposal.md).

![Proposer le sprint : les tâches proposées en pointillés violets avec leur raison, la ligne de capacité et ce qui passe dessous](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/sprint-proposal.png)

### Règle des temps

Chaque tâche estimée montre trois fourchettes de temps sur une petite règle (échelle log, de 5 min à 3 semaines) : **agents seuls** (violet), une personne **aidée de l'IA** (sarcelle) et une personne **sans IA** (orange). Le survol d'une carte donne la source et la fiabilité de chaque fourchette ; la carte « Temps estimé » du détail ajoute la relecture de la PR puis, une fois la tâche finie, le temps réel des agents et le temps gagné.

- **Agents** : calibrés sans modèle sur le temps de travail des agents (en cours et revue IA) des tâches finies du projet, par points et par type ; valeurs de départ tant que 5 tâches ne sont pas finies.
- **Personnes** : le temps noté sur les tickets Jira importés, sinon le barème points → heures de l'équipe (Paramètres › Projet › « Temps estimés », qu'« Affiner avec l'IA » ajuste avec le fournisseur de son choix), sinon des valeurs de départ. Avec l'aide de l'IA : les temps déclarés par l'équipe, sinon le barème multiplié par un facteur d'aide (0,5 à 1 par défaut).
- **Déclarer son temps** est facultatif et coupé par défaut : une tranche (« 1–2 h ») gardée sur la tâche sans aucun nom, lue seulement en agrégé. Sur un serveur d'équipe, un admin l'active, les membres en sont prévenus, et la couper efface toutes les déclarations.
- **Rapports** : « Estimé contre réel » (les fourchettes des agents ont-elles tenu, visé : environ 60 %) et « Temps gagné ».
- **Vie privée** : seul le temps machine des agents est mesuré ; rien n'est compté par personne.
- **Serveur et téléphone** : le bureau calcule les mêmes chiffres depuis le tableau du serveur ; l'app mobile montre la règle sous chaque carte et une section « Temps estimé » sur la carte.

Conception : [task-time-ranges.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/task-time-ranges.md).

![Temps estimé et réel d'une tâche finie](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/time-ruler-light.png)

### Travailler vite sur le tableau

- **Couleurs des cartes** : chaque carte prend la couleur de son type (14 types en 5 familles : fonctionnalité, correction, refactorisation, sécurité…), lu depuis son genre, sa catégorie, sa sévérité et son origine, sans rien à remplir ; un aperçu s'ouvre après 700 ms de survol. Une carte terminée montre le temps des agents, les tokens et le coût, qui l'a créée et qui l'a lancée.
- **Ajout rapide** depuis Planification, File d'attente et En cours : une carte par ligne collée ; « + » dans En cours crée la carte et la démarre.
- **Clic droit** sur une carte ou une colonne : les mêmes actions que « ⋮ » (Type ▸, Priorité ▸, Modifier…). Le clic avec **Ctrl/Maj** et Ctrl+A sélectionnent plusieurs cartes pour des actions en masse, et une sélection entière se glisse d'un coup ; une suppression attend quelques secondes et Ctrl+Z la reprend ; F2 renomme en place, les flèches passent d'une carte à l'autre et Ctrl+/ montre les touches.
- **Bandeaux de colonne** : chaque en-tête est teinté de la couleur de la colonne, avec un gros compteur, une jauge de capacité (créneaux d'En cours, limite WIP) qui passe à l'ambre et une ligne de résumé masquable.
- **Avant le premier démarrage**, la machine est vérifiée (git, un premier commit, le compte) et une carte courte est relue une fois par l'IA, qui peut poser jusqu'à trois questions ; elle ne bloque jamais le départ.

Conception : [kanban-quick-edit.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/kanban-quick-edit.md), [kanban-card-colors.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/kanban-card-colors.md), [kanban-columns.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/kanban-columns.md), [task-readiness.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/task-readiness.md).

### Interroger le tableau

Posez une question dans n'importe quelle langue (« l'export CSV a-t-il déjà été fait ? ») et obtenez tous les tickets liés, avec la feuille de route, les idées et les changements fusionnés. Le modèle du provider choisi traduit la question vers les langues du tableau, les mots (BM25) et le sens (un modèle d'embeddings, local d'abord) classent les candidats, et le modèle juge ce que la réponse couvre ; sans modèle, le classement répond seul. « Vérifier une idée » dit à un product owner si une fonctionnalité prévue existe déjà. Cela marche sur un tableau local, sur celui d'un serveur d'équipe depuis le bureau, et dans l'app mobile. Conception : [board-ask.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/board-ask.md).

### Où tournent les longues suites

Avant une revue QA complète, l'app décide sans modèle où tourne la suite complète du projet : sur cette machine, sur la CI de la forge depuis la branche de la tâche poussée sans PR (GitHub Actions, Azure Pipelines, GitLab CI, Bitbucket Pipelines, Jenkins), ou sur le serveur WorkPilot, d'après le CPU, la RAM, le GPU et la VRAM libres et la charge mesurée de la suite ; sans place, la suite attend son tour, elle n'est jamais sautée. Les tests touchés passent d'abord, le choix d'une carte l'emporte sur celui du projet, la fusion attend pendant que la CI tourne, et après une fusion les autres cartes vertes reprennent la nouvelle base et repartent. Conception : [test-placement.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/test-placement.md), [suite-base-refresh.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/suite-base-refresh.md).

### Reprendre après une fermeture ou un plantage

Fermer WorkPilot met en pause les tâches qui tournent (la même pause que le bouton Pause, dans chaque copie de la spec), et le démarrage suivant demande lesquelles reprendre. Chaque tâche montre son projet, son provider et son modèle, la façon dont elle s'est arrêtée (WorkPilot fermé, WorkPilot arrêté sans se fermer, ou « Arrêter tous les agents ») et où elle repartira : Spec, Plan, Code n/m avec la prochaine sous-tâche, ou QA.

- **Cochées par défaut** : ce que l'app a interrompu. Un « Arrêter tous les agents » ou un « stop » à l'assistant vocal est listé décoché, et une tâche dont la reprise échouerait tout de suite (connexion Claude expirée pour une tâche sur Claude, dossier de spec disparu) est décochée avec la raison et un lien « Se reconnecter ».
- **Limite « En cours »** : celle de chaque projet est respectée ; au-delà, une tâche attend et part quand une place se libère.
- **Plus tard** (ou Échap) : les tâches restent en pause et ne sont pas reproposées au démarrage suivant. Leur carte affiche **Interrompue**, avec comment et quand dans l'infobulle, et un bouton Reprendre ; une carte en pause n'est jamais lue comme « Bloqué », donc la récupération ne remet jamais à zéro la sous-tâche où elle s'était arrêtée. « N tâches interrompues · Reprendre… » dans la barre du Kanban rouvre la liste.
- **Paramètres > Paramètres d'agent** : Me demander (par défaut), Tout reprendre (ce que l'app a interrompu, sans vos propres arrêts) ou Ne rien reprendre. « La prochaine fois » dans le dialogue enregistre le même choix.

Chaque reprise suit le chemin du bouton Reprendre : le backend reprend la phase depuis le dossier de la spec, continue la sous-tâche en cours et rouvre la session Claude quand il y en a une, sur tous les providers. Conception : [pause-resume.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/pause-resume.md).

**Avec un serveur d'équipe.** Un run qui tournait quand le serveur d'équipe a redémarré s'affiche **Interrompu**, pas échoué, et la même invite le liste : dans l'app de bureau au démarrage ou à la connexion, et dans l'app mobile une fois connecté. Vos runs sont cochés ; un propriétaire du projet voit aussi ceux de l'équipe, décochés, avec qui les a lancés. Reprendre relance la même phase avec le même modèle et les mêmes droits que Démarrer (un build parti approuvé garde son approbation) ; Plus tard les met de côté sur le serveur, donc aucun autre appareil ne les repropose.

![Au démarrage : les tâches interrompues, chacune avec son moteur, sa façon de s'arrêter et l'étape où elle repart](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/interrupted-tasks.png)

### Actions disponibles sur une carte

- **Preview** (icône écran) — lance l'app dans l'**App Emulator** intégré
- **Open Terminal** — ouvre le terminal de l'agent associé
- **View Diff** — voir les changements fichier par fichier
- **Merge / Create PR / Discard** — actions finales
- **Regenerate** — relancer une phase donnée

> 💡 Les colonnes sont **personnalisables** : `kanban-settings-store.ts` permet d'ajouter/supprimer des colonnes et d'automatiser les transitions.

---

## 🧑‍💻 Agent Terminals

![Agent Terminals](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/terminals.png)

Jusqu'à **12 terminaux IA en parallèle**, chacun avec sa propre session d'agent (Claude Code, Codex, Copilot…) dans le worktree d'une tâche.

- **One-click task context injection** : bouton pour injecter automatiquement le contexte d'une tâche (spec, fichiers pertinents)
- **xterm.js 6 avec WebGL** pour une expérience terminal native
- **Profil Claude par terminal** : vous pouvez utiliser plusieurs comptes sur différents terminaux
- **Historique complet** des sessions précédentes

Chaque terminal est piloté par un **daemon PTY** (`pty-daemon.ts`) qui gère le cycle de vie du processus et transmet les évènements à l'UI via IPC.

---

## 🛰 Mission Control

Tableau de bord pour superviser **plusieurs agents simultanément**.

Ce que vous voyez :
- 📊 **Grille d'agents** — chaque cellule = un agent actif
- 📈 **Métriques en temps réel** : tokens consommés, durée, progression
- 🧠 **Chain-of-thought** — flux de raisonnement des agents
- 📁 **Fichiers modifiés** en direct par chaque agent
- 💰 **Budget cumulé** et alertes de coût
- 🎚 **Contrôles** — pause, resume, reprioriser, annuler

Idéal pour les scénarios **multi-tâches** et **multi-repo**.

---

## 💬 Insights

Chat IA dédié à l'**exploration de votre code**.

- Recherche sémantique alimentée par grepai / vector embeddings
- Réponses citées avec liens cliquables vers les fichiers
- Historique de conversation persistant
- Filtres par dossier / langage / date

![Insights](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/insights.png)

Exemples de questions :
- « Où est gérée l'authentification ? »
- « Quels endpoints utilisent le service Redis ? »
- « Qu'est-ce qui a changé dans les 30 derniers jours sur le module de paiement ? »

---

## 💡 Ideation

Découverte **proactive** d'améliorations potentielles dans votre code :

| Catégorie | Ce qui est analysé |
|-----------|-------------------|
| **Performance** | Boucles inefficaces, requêtes N+1, absence de cache, bundle size |
| **Sécurité** | OWASP Top 10, dépendances vulnérables, secrets exposés |
| **Qualité** | Duplication, complexité cyclomatique, couverture de tests |
| **Documentation** | Fonctions non documentées, README obsolètes |
| **UI/UX** | Accessibilité, responsive, contrastes |

Chaque suggestion peut être **convertie en tâche** d'un clic.

![Ideation](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/ideation.png)

---

## 🗺 Roadmap

![Roadmap](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/roadmap.png)

Planification de fonctionnalités assistée par IA :
- Analyse de votre produit et de la concurrence
- Propositions de nouvelles features avec priorisation
- Découpage en phases
- Export en GitHub Milestones / Linear / Jira

---

## 🧩 Visuel vers Code

Dessinez l'architecture en graphe de blocs, puis générez le projet. Chaque bloc porte sa stack, chaque connexion une relation choisie dans une liste adaptée aux deux blocs (gRPC, SignalR, MassTransit, EF Core, AMQP…) et une phrase qui l'explique ; une paire refusée dit pourquoi et quel bloc intercaler, et la barre d'état dit si tout le schéma est cohérent. L'onglet **Import Design** transforme une capture ou un export Figma en composants de la stack du projet, en six étapes visibles.

![Visuel vers Code](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/visual-to-code.png)

![Import Design](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/import-design.png)

---

## 🧪 Studio de génération de tests

Choisissez un fichier et un mode (gaps de couverture, unitaires, E2E, TDD) : les quatre étapes du run s'allument au centre et les tests s'écrivent en direct à droite, dans le framework de la stack du fichier.

![Studio de génération de tests](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/test-generation.png)

---

## 🔁 Migration de code

Dans la Boîte à outils, **Migration de code** analyse une migration de framework, de version ou de langage sur n'importe quelle stack (.NET, Java, Kotlin, Angular, Vue, React, TypeScript, Python, Go, Rust…). Choisissez un exemple ou écrivez votre phrase : la page montre la stack détectée, la cible (la dernière stack nommée : « de React vers Vue » vise Vue), si le planificateur connaît la migration, son risque, ses phases et ses étapes. **Créer la tâche Kanban** confie ce plan à une tâche, qui migre dans un worktree isolé avec la spec, le plan, le code et la QA habituels ; la page elle-même ne modifie jamais le projet.

![Migration de code](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/code-migration.png)

---

## 🏗 Architecture Visualizer

Génère **interactivement** :
- Graphes de dépendances entre modules
- Hiérarchies de composants React / Vue
- Relations entre services backend
- Diagrammes de flux d'appels

Format : **SVG zoomable**, filtres par package/dossier, export en image ou Mermaid.

---

## 📜 Changelog

Génère automatiquement des **release notes** à partir des tâches complétées sur une période donnée.
- Catégorisation : Features / Fixes / Docs / Perf
- Intégration Git tag → version
- Export Markdown prêt à coller dans GitHub Releases

---

## 📊 Analytics

Tableau de bord de **consommation et coût** :
- Tokens consommés par agent, par projet, par période
- Coût estimé par fournisseur
- Taux de réussite des tâches
- Temps moyen par complexité (SIMPLE / STANDARD / COMPLEX)

---

## 🎨 Personnalisation & raccourcis

- **Palette de commandes** (`Cmd/Ctrl+K`) — accès clavier à toutes les fonctions, avec fuzzy search
- **7 thèmes** : Default, Dusk, Lime, Ocean, Retro, Neo, Forest — chacun avec variantes claire/sombre
- **Éditeur de thème custom** : color picker, preview live, import/export JSON
- **Bilingue** : bascule Français ↔ Anglais dans les paramètres

👉 Plus de détails : [Personnalisation](Customization.fr)

---

## ⚙️ Settings

![Paramètres](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/settings.png)

Les paramètres sont groupés par thème (projet, intégrations et connexions, interface et apparence, système et maintenance…), chaque groupe avec sa couleur ; chaque page s'ouvre sur son groupe, son titre et sa description.

| Section | Contenu |
|---------|---------|
| **Comptes IA** | Chaque provider en carte (connexion, réponse, usage, âge de la clé), provider par défaut, chaîne de basculement automatique |
| **Agent Tools → MCP Servers** | Activer/désactiver MCP (Chrome DevTools, grepai, custom) |
| **Intégrations** | GitHub, GitLab, Azure DevOps, Linear, Jira, Teams |
| **Kanban** | Colonnes personnalisées, automatisations |
| **Mémoire** | Activation Graphiti, fournisseur embedder |
| **Apparence** | Thème, langue, police |
| **Sécurité et performance** | Garde-fous des agents, détection d'anomalies (score de confiance), bac à sable : instantanés et retour arrière, mode d'écriture restreint, limites par session |
| **Diagnostic** | Tests de connexion, version des dépendances |

---

### Comptes IA

La page dit combien de providers sont connectés, lequel est par défaut, si le basculement automatique est actif et ce qui demande attention, puis liste chaque provider avec une recherche et des filtres (connectés, à connecter, à vérifier). L'onglet **Basculement auto** ordonne la chaîne qu'une tâche suit quand elle atteint une limite ou perd sa connexion. Voir [Fournisseurs IA](AI-Providers.fr).

![Comptes IA](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/ai-accounts.png)

### Bac à sable

Avant chaque session d'agent, le worktree de la tâche est enregistré comme un commit git caché ; une session arrêtée par la surveillance des anomalies y revient. Le mode restreint ne laisse l'agent écrire que dans les chemins listés, et les limites par session plafonnent le nombre de fichiers écrits, leur taille, etc. Voir [Sécurité](Security.fr).

![Bac à sable](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/sandbox.png)

### En ce moment

Pendant qu'une tâche tourne, son onglet Avancement s'ouvre sur « En ce moment » : la phase et depuis quand, ce que traite l'agent, les sous-tâches terminées, et un accès à ses logs ou à « Guider l'agent ». Ses tickets liés sont juste en dessous.

![En ce moment](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/task-now.png)

### Changements et documents de travail

L'onglet **Changements** d'une tâche montre les fichiers qui composeront sa pull request, mis à jour en direct pendant que l'agent écrit (ajoutés, modifiés, supprimés, renommés, pas encore commités), quel que soit le langage du projet ou le provider IA. On les range par sous-tâche, par dossier ou en graphe ; le diff du fichier ouvert se relit tout seul, « Suivre l'agent » ouvre le fichier qu'il est en train d'écrire, et un fil d'activité dit ce qui vient de changer. Avant le premier fichier, l'onglet renvoie vers les documents de travail ; une fois la branche fusionnée, il montre les fichiers enregistrés par les sous-tâches. « En ce moment », un clic sur une sous-tâche et la carte de revue mènent chacun à Changements, filtré sur cette sous-tâche quand il y a lieu. Sur un serveur d'équipe, le serveur pousse chaque modification au bureau et au téléphone, dont la carte marque le fichier qui vient de changer et ouvre le diff de n'importe quel fichier. Conception : [task-changes-live.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/task-changes-live.md).

![Changements](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/task-changes.png)

**Documents de travail** (l'ancien onglet « Fichiers ») liste tout ce que l'agent a préparé pour la tâche, en trois groupes (ce que la tâche doit faire, comment l'agent s'y prend, rapports et autres fichiers) : la demande, la spécification, le plan lu en phases et étapes avec leur état, le contexte du code, la complexité, les rapports de QA et tous les autres fichiers du dossier de spec écrits pour Claude ou un autre provider. Chacun se lit mis en forme ou brut ; un fichier qui n'est pas du texte ou qui est trop gros est nommé sans aperçu.

![Documents de travail](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/working-docs.png)

### Planification

Paramètres > Planification liste les tâches planifiées de tous les projets : des jours et une heure, ou une expression cron à cinq champs avec ses trois prochains passages ; chacune s'y modifie, se met en pause ou se supprime. Une tâche planifiée peut créer une **chaîne de cartes** (Lint, puis Test, puis Build…) où chaque carte attend la précédente, et la page montre l'avancement de la chaîne. Le planificateur démarre avec l'app ou à la main et regarde l'horloge toutes les 5 à 120 secondes (30 par défaut) ; les plannings d'un projet d'équipe sont tenus par le serveur. Conception : [automations.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/automations.md).

![Planification](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/scheduler.png)


---

## 🧭 Onboarding guidé

Pour bien démarrer après l'installation :

- **Centre de configuration (Setup Hub)** — une checklist guidée post-installation : statut des fournisseurs IA, intégrations à connecter, deep-links vers la bonne section des paramètres. Accessible depuis la barre latérale (Compass), le haut des Paramètres (« Prise en main ») et une bannière sur la page d'accueil sans projet.
- **Visite guidée pas-à-pas** — un mode « Me guider pas à pas » avec **coachmarks** (spotlight) qui surligne chaque cible à l'écran et débloque le bouton « Suivant » une fois l'étape réellement réalisée.

---

## Prochaine étape

➡️ [Créer une spec — du besoin à la spécification validée](Creating-a-Spec.fr)
