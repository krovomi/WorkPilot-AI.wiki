# Feuille de route

Cette page récapitule la **direction** prise par WorkPilot AI. Pour voir le détail des jalons et issues, consultez les [Milestones GitHub](https://github.com/krovomi/WorkPilot-AI/milestones).

> ℹ️ Cette roadmap est **indicative** et peut évoluer — les priorités s'ajustent selon les retours de la communauté.

---

## 🎯 Philosophie

WorkPilot AI vise à devenir le **framework de référence pour le développement logiciel autonome**. Les axes majeurs :

1. **Autonomie** — pousser plus loin le pipeline multi-agents pour réduire l'intervention humaine aux seuls points critiques
2. **Qualité** — augmenter la fiabilité des livraisons (tests, revues, sécurité)
3. **Interopérabilité** — s'intégrer avec tous les outils du dev moderne (IDEs, CI, observabilité, chat)
4. **Accessibilité** — rester utilisable par un développeur solo tout en scalant aux équipes
5. **Ouverture** — rester open source, favoriser l'écosystème (plugins, MCPs, skills communautaires)

---

## 🧭 Versions récentes

### v1.8.0 — Stable actuelle (décembre 2026)

*Les changements d'une tâche en direct, la règle des temps et l'identité « Plan de vol ».* Détail dans le
[CHANGELOG](https://github.com/krovomi/WorkPilot-AI/blob/main/CHANGELOG.md).

- **Changements en direct** : l'onglet Changements d'une tâche liste les fichiers de sa future pull
  request pendant que l'agent écrit (ajoutés, modifiés, supprimés, renommés, pas encore commités), par
  sous-tâche, par dossier ou en graphe, avec le diff du fichier ouvert qui se relit tout seul, « Suivre
  l'agent » et un fil d'activité ; « En ce moment », les sous-tâches et la carte de revue y mènent, et le
  graphe des modifications en devient une vue. Sur un serveur d'équipe, le serveur pousse chaque
  modification au bureau et au téléphone, qui ouvre le diff de n'importe quel fichier
- **Documents de travail** (l'ancien onglet « Fichiers ») : la demande, la spécification, le plan lu en
  phases et étapes avec leur état, le contexte du code, la complexité, les rapports de QA et tous les
  autres fichiers écrits pour n'importe quel provider, lisibles ou bruts
- **Règle des temps** : trois fourchettes de temps par tâche estimée (agents seuls, avec l'aide de l'IA,
  sans IA), chacune avec sa source et sa fiabilité, sur les cartes, la tâche, la liste et la frise ; celle
  des agents calibrée sans modèle sur leur temps réel, les humaines sur le temps noté dans Jira, le
  barème de l'équipe (affinable par l'IA) ou le temps déclaré (coupé par défaut, réservé à
  l'administrateur sur un serveur) ; planification du sprint en points ou en temps, rapports « Estimé
  contre réel » et « Temps gagné » ; aussi sur un serveur d'équipe et le téléphone. Les points restent
  l'unité du sprint
- **« Tout mettre à jour »** dans Outils CLI lance toutes les mises à jour des CLI d'agents en même
  temps ; un échec n'arrête plus les autres
- **Identité visuelle « Plan de vol »** : nouvelle icône de l'app sur Windows, macOS et Linux, nouvelles
  icônes iOS et Android (avec les icônes à thème d'Android 13), le logo dans les e-mails du serveur
  d'équipe (intégré, rien n'est chargé depuis Internet), des bannières README et wiki qui suivent le
  thème clair ou sombre de GitHub, et la charte dans `docs/brand.md`

### v1.7.0 — 5 décembre 2026

*Jira de bout en bout, des tâches liées aux tickets, Azure OpenAI et des tâches planifiées.* Détail dans le
[CHANGELOG](https://github.com/krovomi/WorkPilot-AI/blob/main/CHANGELOG.md).

- **Jira de bout en bout** : Jira Cloud, Data Center et Server (jeton d'API, jeton à portées ou jeton
  d'accès personnel), un compte enregistré une fois dans Paramètres > Comptes des forges et Jira et
  choisi par projet ; le panneau d'import laisse Jira faire la recherche (mots, mes tickets, sprint en
  cours, non terminés, JQL, pages suivantes) ; un ticket importé garde ses points, son sprint, son
  épopée, son parent, ses étiquettes et son composant, n'est jamais importé deux fois et s'actualise ;
  le lien de la PR, un commentaire et un changement de statut repartent vers le ticket à l'ouverture
  et à la fusion de la PR ; les agents reçoivent le Jira du projet en serveur MCP, en lecture seule
  sauf autorisation ; la même chose sur un serveur d'équipe avec le jeton de chacun, et sur le téléphone
- **Tickets liés** : lier à la main une tâche à un ticket Jira, un work item Azure DevOps ou une issue
  GitHub ou GitLab, lu avant le lien, avec un commentaire sur le ticket qui nomme la tâche (retiré quand
  on délie), un badge par ticket sur la carte et la recherche par clé ; sur le bureau, un serveur
  d'équipe et le téléphone
- **Azure OpenAI**, un vrai provider : endpoint, clé et déploiements, un compte par ressource, la clé
  n'allant qu'à son propre endpoint, les comptes de chaque membre sur un serveur d'équipe et le téléphone
- **Paramètres > Planification** : les tâches planifiées de tous les projets, des jours et une heure ou
  une expression cron avec ses prochains passages, des chaînes de cartes qui démarrent l'une après
  l'autre, et un planificateur qui démarre avec l'app ou à la main et regarde l'horloge toutes les 5 à
  120 secondes
- **« En ce moment »** en tête de l'onglet Avancement d'une tâche qui tourne : la phase, ce que traite
  l'agent, les sous-tâches terminées, un accès aux logs et à « Guider l'agent »
- **Captures dans la pull request** : une tâche qui change un écran en prend l'avant et l'après,
  remplace les données personnelles par des fausses du même format et les montre dans sa PR sur
  GitHub, GitLab, Azure DevOps et Bitbucket ; un onglet Captures dans la tâche, un appareil photo sur la
  carte, relecture et publication depuis le téléphone
- **Reprendre ce qui a été interrompu** : les tâches coupées par la fermeture de l'app ou un plantage,
  et les runs coupés par un redémarrage du serveur d'équipe, affichent « Interrompue » et se reprennent
  là où elles se sont arrêtées
- **Qualité** : code mort retiré de toute la codebase, couverture de tests portée à 99,5 % (backend) et
  96 % (interface) avec de nombreuses corrections trouvées en chemin, et durcissement de la sécurité du
  serveur, de l'app de bureau et de l'app mobile

### v1.6.1 — 28 novembre 2026

*Planifier et proposer un sprint avec l'IA, et des dates dans la langue de l'app.* Détail dans le
[CHANGELOG](https://github.com/krovomi/WorkPilot-AI/blob/main/CHANGELOG.md).

- **Planifier un sprint** : la vue Planifier montre une jauge de capacité en points face à la
  vélocité des 3 derniers sprints (ou une cible pour un premier sprint) et la disponibilité de
  l'équipe en % ; les tâches se glissent ou s'envoient au clavier, le dernier déplacement s'annule,
  le backlog a des filtres rapides (urgentes, bugs, non estimées) et « Estimer », les tâches
  reportées et en attente sont marquées, et un sprint planifié démarre depuis la vue
- **Proposer le sprint** : depuis le bandeau du sprint, la vue Planifier ou un nouveau sprint, on
  règle l'objectif, la capacité et l'intention (Équilibré, Plus prudent, Bugs d'abord, Autour du
  but) ; des règles classent le backlog et ajoutent d'abord ce qu'une tâche attend, le modèle du
  provider choisi compose le sprint avec une raison par tâche, les meilleures qui n'y tiennent pas
  restent sous la ligne de capacité, avec des variantes et un objectif proposé, puis « Ajouter
  N tâches », annulable ; sans modèle, les règles proposent seules
- **Le sprint en cours au-dessus du Kanban** : dates, jours restants, avancement, ses tâches seules,
  le planifier, le démarrer ou le terminer
- **Des dates dans la langue de l'app** : 28/11/2026 et 14:30 en français, 11/28/2026 et 02:30 PM en
  anglais, calendrier qui commence le lundi en français, sur le bureau et le mobile, plus aucune date
  brute
- **Corrections** : la microVM Docker d'une tâche n'atteint que l'allowlist de la tâche, une commande
  arrêtée au délai s'arrête aussi dans la VM, sbx démarre sans les identifiants de l'hôte ; les builds
  de release demandent un Node.js accepté par le REA épinglé

### v1.6.0 — 28 novembre 2026

*Un Kanban agile qu'on interroge, plusieurs comptes par IA et par forge, et des suites longues placées là où elles tiennent.* Détail dans le
[CHANGELOG](https://github.com/krovomi/WorkPilot-AI/blob/main/CHANGELOG.md).

- **Kanban agile, comme Jira** : colonnes Échec et Abandonnée avec la raison, drapeau Bloquée,
  sprints avec points, couloirs, affichages Tableau / Liste / Frise, rapports (burndown, vélocité,
  flux cumulé, temps de cycle, débit), étiquettes, filtres rapides, vues enregistrées et archivage
  auto, en local comme en mode serveur
- **Interroger le tableau** dans n'importe quelle langue : tous les tickets, éléments de feuille de
  route, idées et changements fusionnés liés, classés par le sens avec un modèle d'embeddings local
  d'abord, et « Vérifier une idée » pour une fonctionnalité prévue ; sur le bureau, un serveur
  d'équipe et le téléphone
- **Un tableau plus rapide** : cartes colorées par type avec aperçu au survol, ajout rapide, clic
  droit, sélection Ctrl/Maj avec actions en masse et Ctrl+Z, bandeaux de colonne avec jauge de
  capacité, faits d'exécution sur les cartes terminées, courte vérification par l'IA avant le départ
- **Plusieurs comptes par provider IA et par forge** : un compte par défaut, dépense et budget
  mensuel par compte, un compte épinglé par projet ou par carte, bascule d'abord vers les autres
  comptes du même provider ; Copilot, Codex CLI et Gemini CLI avec plusieurs connexions ; les comptes
  de chaque membre sur un serveur d'équipe
- **Nouveaux providers et forges** : OpenRouter et Hugging Face comme providers à part entière,
  Bitbucket Cloud comme forge
- **Où tournent les longues suites** : ici, sur la CI de la forge depuis une branche poussée sans PR,
  ou sur le serveur, d'après les ressources libres de la machine ; tests touchés d'abord, autres
  cartes vertes remises sur la nouvelle base après une fusion
- **Niveaux d'approbation** N0 à N3 sur chaque pull request, voie express pour les PR de
  dépendances ; **mode code** (`run_script`, REPL de Claude Code) ; une **microVM Docker Sandboxes**
  par tâche, en option
- **Serveur d'équipe** : usage mesuré dans le cadre du RGPD (mon utilisation, export, effacement,
  activité des pages coupée par défaut), rapport quotidien par e-mail, budgets mensuels de jetons par
  personne, groupe et projet, page de santé et métriques Prometheus, mot de passe oublié, tout
  fournisseur OpenID Connect, installation configurable pour un VPS, le réseau local ou un seul poste
- **App mobile** refaite : onglets par projet, boîte « Pour vous », recherche et actions rapides sur
  le tableau, mise en page tablette, chat d'équipe, interroger le tableau, vue d'ensemble de
  l'organisation
- Aussi : vagues d'exécution, saisons du Pixel Office, partage et export vidéo des replays, matrice
  d'appareils, enregistreur du Browser Agent, surveillance et rollback des déploiements, revue de PR
  qui apprend, cycle de vie de la mémoire, politique de gouvernance, WinDev, REA et de nombreuses
  corrections

### v1.5.0 — 10 novembre 2026

*Garde-fous en code, red team et agents qualité pour toutes les stacks.* Détail dans le
[CHANGELOG](https://github.com/krovomi/WorkPilot-AI/blob/main/CHANGELOG.md).

- **Garde-fous en code** : une politique versionnée, par couches, que les agents ne contournent
  pas, appliquée aussi dans les worktrees ; chaque résultat d'outil est analysé contre l'injection
  de prompt avant que l'agent ne le lise
- **Red team** : après la QA, un agent essaie de casser ce que la tâche a construit, jugé par
  l'exécution de WorkPilot
- L'**essai à blanc** rejoue le plan d'une spec sur la branche de base avant le build ; la **garde
  des migrations** relit les migrations d'une tâche (perte de données, renommage, NOT NULL sans
  défaut, verrous) pour toutes les stacks
- **Des agents qualité pour toutes les stacks** : accessibilité (score WCAG 2.2 par critère et par
  page, scan dynamique), i18n (clés proposées, pluriels, RTL), veille des contrats d'API (contre la
  branche cible, consommateurs, porte de QA), dérive de la doc, tests instables (cause et carte de
  correction), preuves de conformité, onboarding raconté par rôle ; les corrections vont sur une
  branche de revue
- Le **Release Train** livre les services d'un fichier approuvé dans l'ordre des dépendances, avec
  contrôles de santé et smoke tests, un clic par service de production et un rollback en cascade
- **Chirurgien de l'historique Git** : regrouper, renommer et découper les commits d'une branche sur
  une nouvelle branche au code identique, jamais poussée
- **Arbitre du Best-of-N** quand les variantes ne font pas la même chose ; **budget carbone**
  mensuel avec export ESG ; les **incidents de production** (Sentry ou une boîte de dépôt)
  deviennent des cartes de correction
- **Notebooks** : dépendances entre cellules, exécution en noyau neuf sans identifiants, cellules
  longues changées en fonctions sur une carte de revue
- **Coach personnel** : votre style de code par langage, appris de votre historique git et du lint,
  donné au codeur et au correcteur QA ; modifiable et exportable
- **Corrections** : la release se construit de nouveau sur le tag, « Installer SOUL.md » dans l'app
  installée ; **sécurité** : deepmerge corrigé dans l'application mobile

### v1.4.1 — 9 novembre 2026

*Tout code généré passe par une branche et une PR relue, et le menu de gauche s'allège.* Détail dans le
[CHANGELOG](https://github.com/krovomi/WorkPilot-AI/blob/main/CHANGELOG.md).

- **Tout passe par une revue** : le studio de tests, Import Design, le journal des modifications, le
  pair programming et la commande rapide du Kanban écrivent sur la branche d'une carte « Code généré »
  en Revue humaine ; vous relisez le diff, puis « Créer la PR »
- **Un menu de gauche plus léger** : un rail d'espaces, « Mon menu » pour les pages épinglées et
  récentes, la Boîte à outils en quatre hubs (20 entrées deviennent 9), les 14 pages en bêta dans un
  **Labo**, une proposition de masquer les pages inutilisées depuis 30 jours ; Ctrl+K et `/`
  trouvent les 77 pages par leur nom, leur groupe ou un mot-clé
- **Kanban** : une colonne « PR ouverte », un filtre « Générée par une page », **Purger** les
  worktrees des cartes terminées (une PR fusionnée supprime aussi son worktree et sa branche locale)
- **Des diffs aux couleurs de git** dans tous les thèmes, coloration syntaxique pour toutes les
  stacks, mots modifiés surlignés, mode côte à côte « Auto » et diffstat par fichier
- **Premier lancement** : l'assistant configure toutes les IA (Codex, Copilot, Gemini, OpenCode,
  Ollama, Mistral…) et son dernier écran dit honnêtement lesquelles sont connectées
- **Multi-dépôts** sur le provider, le modèle et l'effort choisis ; les **déclencheurs CI/CD**
  lancent le pipeline (GitHub Actions, GitLab CI, Azure Pipelines, Jenkins) quand un agent ouvre la
  PR d'une tâche ou quand elle est fusionnée
- **Boucle d'apprentissage** : les builds sont analysés par un modèle du provider choisi, et les
  leçons atteignent aussi le rédacteur de spec et son critique
- **La charte UI suit le thème de couleurs actif**, Import Design, le studio de tests et le canvas
  Visuel vers Code compris
- **Corrections** : studio de tests, commande rapide avec un abonnement Claude et tous les
  providers, Mistral/DeepSeek/Grok hors de l'app installée, suppression d'un projet serveur qui
  arrête d'abord ses agents, URL du webhook Slack/Teams chiffrée, « Copier le chemin » sous WSL
- **Sécurité** : alertes de dépendances corrigées (oauthlib 4.0.1, glob, minimatch, fast-uri dans
  le renderer archify embarqué)

### v1.4.0 — 8 novembre 2026

*Une seule charte UI, et les grosses tâches se découpent toutes seules en petites PR.* Détail dans le
[CHANGELOG](https://github.com/krovomi/WorkPilot-AI/blob/main/CHANGELOG.md).

**Une seule charte UI**
- Tous les modules (Espace de travail, Agents, Développement, Explorer, Git, Planification, Boîte à
  outils) et toutes les pages de paramètres dans le style de « Visuel vers Code » : en-tête à kicker,
  onglets en pastilles avec compteurs, cartes à rail coloré, un seul bouton principal dans une barre
  de commande en bas ; paramètres traduits et groupés par thème coloré

**Les grosses tâches se découpent en petites PR**
- Après la planification, une tâche au-delà du plafond de son type (100 lignes à relire pour un
  correctif urgent, 200 pour un bug ou une montée de version, 300 pour un refactoring, 400 pour une
  feature, des tests ou de la doc) devient des cartes « Partie k/N », une PR chacune
- Les parties indépendantes avancent en parallèle, les dépendantes s'empilent ; une partie fusionnée
  (GitHub, GitLab, Azure DevOps) fait avancer la suivante
- Une couleur, une marque et une étiquette `groupe/<id>` par groupe, sur le Kanban, le téléphone et la forge

**Modules refaits**
- **Visuel vers Code** vérifie toute l'architecture : liens attendus ou refusés avec leur raison,
  relations par paire de stacks, technologies incompatibles, panneau « Points d'attention »
- **Import Design** : 15 stacks détectées, six étapes en direct, fichiers relus écrits dans le projet
- **Studio de génération de tests** : gaps de couverture, unitaires, E2E et TDD en 14 langages
- **Docs et dérive** : couverture par langage, commentaires de doc dans la convention de chaque langage

**Toutes les stacks** : revue de code et refactoring, tests de régression, catalogues i18n, train de
release, snapshots d'environnement et générateur de pipeline pour .NET, Java, Kotlin, Go, Rust, PHP,
Ruby, Dart/Flutter, Swift, Elixir et d'autres.

**Et aussi** : l'encart « Plateformes mobiles » s'adapte au projet ; mise à jour en un clic de
OpenCode, Antigravity, pi, Gemini CLI et Hermes ; environnement Python reconstruit quand son
interpréteur a disparu ; Sentinelle de dépendances et Migration de code honnêtes.

### v1.3.4 — 7 novembre 2026

*L'équipe partage tout, et l'agent se guide pendant qu'il travaille.* Détail dans le
[CHANGELOG](https://github.com/krovomi/WorkPilot-AI/blob/main/CHANGELOG.md).

**Mode serveur complet**
- Toutes les features partagées sur un projet du serveur : tableau, roadmap, idéation, insights,
  contexte, changelog, analyses, vues GitHub et GitLab, revues IA, automatisations, à jour en direct
- Organisations isolées, rôles et permissions, groupes d'utilisateurs, administrateurs ; chaque run
  ne voit que son projet sur le disque (Landlock) ; jetons de tâche limités à une carte
- Collaboration d'équipe : présence, chat d'équipe, cartes prises, modifications croisées sans écrasement

**App mobile** (iOS et Android) — le Kanban du serveur, la création et le détail des cartes, les
runs, l'approbation d'un plan depuis sa notification, le tableau de bord, Insights, roadmap,
GitHub et GitLab, l'administration et les invitations.

**Piloter l'agent**
- **Guidage** : un message à l'agent en cours de route, depuis la tâche, le téléphone ou la CLI
- **Pointer un élément** de l'aperçu de la tâche et dire quoi changer
- **Revue guidée** : le diff dans l'ordre du plan, sous-tâche par sous-tâche, avec des commentaires
  de ligne envoyés au fixer
- **Tâches empilées** sur la branche d'un prérequis, liées avec `gh stack`
- **Point périodique** des tâches longues sur les canaux de notification

**Prouver**
- Portes dures après la QA : paquets inventés (`deps-exist`), tests qui ne mordent pas
  (`tests-bite`), preuves formelles (`proof-checks`)
- Recette de worktree par stack, et la vôtre dans `.workpilot/worktree.toml`
- **Agent Trace** : quelles lignes de la PR l'IA a écrites, et un dossier de provenance par PR
- Traçabilité : chaque exigence reliée à ses fichiers et à ses tests, gardée après la fusion
- Vidéo du scénario de vérification, GIF dans la PR, comparaison avec la branche de base
- Revue croisée par un second moteur, règles apprises des revues, moteur recommandé par type de
  carte, règle candidate mesurée sur le banc

**Sécurité** — épinglage des outils MCP, SBOM et attestation de provenance à chaque release,
garde d'injection mesuré sur 51 charges, âge des clés d'API.

**Ailleurs** — le Kanban depuis les autres apps d'IA par MCP (Claude Code, Codex, Gemini CLI,
Copilot, Cursor, Claude Desktop, Windsurf, OpenCode, Hermes), CLI manquants installés en un clic, assistant vocal global (Ctrl+Shift+Espace), Visuel vers Code en graphe de nœuds avec vos briques,
migrations .NET 8 → 9 → 10 → 11 une version à la fois, Hermes 0.23, profils par défaut sur
Claude 5.5, interface harmonisée et traduite partout.

### v1.3.2 et v1.3.3 — 28 et 29 octobre 2026

L'application démarre de nouveau (1.3.2), la reconnexion Claude tient sous Linux et WSL (1.3.3),
et le wiki suit chaque release.

### v1.3.1 — 28 octobre 2026

*La carte va jusqu'au bout, et l'effort annoncé est celui reçu.* Détail dans le
[CHANGELOG](https://github.com/krovomi/WorkPilot-AI/blob/main/CHANGELOG.md).

**Onze nouveautés** (annexe G de l'audit)
- **La carte suit sa PR jusqu'au merge** : check rouge et fil de revue partent au QA fixer, commit
  vérifié puis poussé, jamais en force ; le merge reste humain
- **Mode objectif** : une commande et son code de sortie disent quand une tâche est finie
- **« Besoin de toi »** : notification bureau, ntfy ou Telegram quand une tâche attend ; plan
  approuvable depuis Telegram
- **Traces OpenTelemetry GenAI** identiques pour tous les providers
- **Best-of-N** : une tâche construite 2 à 4 fois, classée sur des chiffres, la personne choisit
- **Automatisations** : issue étiquetée, CI rouge ou horaire → une carte brouillon
- **Agents ACP**, Gemini CLI d'abord, avec les questions de l'agent sur la carte
- **Bac à sable de l'OS** (bubblewrap, Seatbelt) autour des commandes d'agent
- **MCP 2026-07-28** : tasks et MCP Apps dans le panneau de tâche
- **Banc de rejeu** : vos cartes terminées rejouées par chaque moteur, jugées par des tests cachés
- **Applications Windows** (WPF, WinForms, WinUI) vérifiées par UI Automation

**Effort honnête** — chaque provider reçoit l'effort sur sa propre échelle, et le sélecteur affiche
ce qui est réellement envoyé.

**Durcissement** (lots M1 à M10) — aucune commande construite depuis l'interface, aucun secret
stocké dans le renderer, frontière renderer → main vérifiée, CI qui construit et migre l'image
serveur, contrats d'architecture testés, 17 800 lignes de code mort retirées, cycle `core ⇄ agents`
ramené de 81 à 26 unités.

**⚠️ Incompatible** — le démon « Continuous AI » est retiré, remplacé par les automatisations.

### v1.3.0 — 20 octobre 2026

*pi, filigranes, CI lisible.* pi (pi.dev) comme harness et comme provider (modes JSON et RPC,
garde-fou d'écriture) ; les caractères invisibles qui portent une marque de provenance sont
retirés de chaque fichier écrit par un agent ; la CI nomme le test qui échoue.

### v1.2.x — août 2026

Workflows déclaratifs, skills au standard Agent Skills, 141 alertes de code scanning traitées
(1.2.0) ; build macOS Intel et chaîne de release fiabilisée (1.2.1).

### v1.1.0

*Multi-Provider, Formula Lab & agents autonomes.* Plus de 150 fonctionnalités
et 150 correctifs depuis la 1.0.0. Détail complet dans le
[CHANGELOG](https://github.com/krovomi/WorkPilot-AI/blob/develop/CHANGELOG.md).

**Indépendance vis-à-vis du fournisseur**
- Chaque phase peut tourner sur Claude, OpenAI, Gemini, Grok, GitHub Copilot,
  Azure OpenAI, un Ollama local ou n'importe quel endpoint compatible OpenAI
- Cœur *one-shot* et journal de conversation neutres, rejoués sur le nouveau
  moteur à la reprise
- Catalogues de modèles live + statiques unifiés, registre de modèles centralisé

**Contrôle d'exécution**
- **Hot-Swap LLM** — changer de fournisseur, de modèle ou d'effort de
  raisonnement en cours de tâche
- **Pause & reprise** sur tous les statuts, avec bascule de fournisseur
- **Re-run par phase** — refaire planification, code ou validation à la demande

**Kanban & workflow**
- **Formula Lab** — estimation coût/succès avant lancement par
  Fournisseur × Modèle × Effort, calibrée sur l'usage réel, tarifs en EUR
- Revue humaine guidée orientée PR, « approuver & clore », abandon réversible
- Filtres à chips, duplication de tâche, barre de commandes rapide

**Nouveaux agents**
- Consensus Arbiter, Agent Coach, Carbon Profiler, Release Coordinator
- Flaky Test Detective, Virtual Reviewer, Blast Radius, Bounty Board
- Agent Debugger avec points d'arrêt persistants, et Agent Replay

**Visuel & design**
- Design-to-Code et canevas de programmation visuelle
- Preuve visuelle par capture automatique, intégrée aux commentaires de PR
- App Emulator embarqué dans la modale de tâche

**Déploiement & équipe**
- **Mode serveur multi-utilisateurs** — JWT / Microsoft Entra, claims par
  utilisateur, gestionnaire d'exécutions, inscription sur invitation
- Bots Slack / Teams, canaux d'alerte Self-Healing réels

**Mémoire & optimisation**
- Mémoire Graphiti et boucle d'apprentissage continue
- Optimisation des tokens : prompt système, mapping d'effort, cache de prompt,
  compaction de contexte
- Tableau de bord d'usage, prédicteur et estimateur de coût

**Sécurité**
- Chiffrement de la piste d'audit, garde anti-injection, gouvernance des
  licences, durcissement SSRF sur les webhooks sortants

---

## 🚧 En cours de développement

### IDE integrations
- Extension **VS Code** : piloter WorkPilot AI depuis l'éditeur
- Plugin **JetBrains** (IntelliJ, PyCharm, WebStorm…)
- Plugin **Neovim** pour les fans du clavier

### Voice Control avancé
- ✅ Assistant vocal global avec STT local (Whisper), livré en 1.3.4
- Dictée de specs en langage naturel
- STT cloud

### Collaboration multi-utilisateurs
- Sessions partagées en équipe sur une même instance
- Revues collaboratives de spec
- Historique des actions par utilisateur

### Plugin SDK
- Framework officiel pour écrire des plugins tiers
- Marketplace enrichie avec système de ratings
- Sandbox d'exécution renforcée pour les plugins tiers

---

## 🔭 Court terme (prochains trimestres)

### Agents enrichis
- **Security Agent** dédié : audit continu OWASP, CVE tracking
- **DevOps Agent** : Infrastructure as Code (Terraform, Pulumi)
- **Data Agent** : exploration et analyse de datasets, génération de DB schemas

### Skills communautaires
- Repository officiel de **skills contribués** (migration-specific, domain-specific)
- Versioning et dépendances entre skills
- Benchmarks publics pour comparer les skills

### Support de plus de langages
- Meilleure détection Rust, Go, Kotlin, Swift, Elixir
- Outils spécifiques (cargo, rustfmt, gradle, fastlane…)

### UX améliorations
- Mode **Focus** (UI minimaliste pour 1 agent actif)
- Command palette enrichie avec historique et favoris
- Notifications natives OS granularisables

---

## 🔮 Moyen terme

### Mode Équipe / Serveur
- Déploiement self-hosted en mode serveur
- SSO (SAML, OIDC)
- Gestion de rôles et permissions (admin / contributeur / reviewer)
- Audit logs centralisés

### Multi-LLM orchestration
- Répartir automatiquement les sous-agents sur **plusieurs modèles** (ex : Opus pour le planning, Sonnet pour le coding, Haiku pour la revue)
- Apprentissage automatique du meilleur mix selon le type de tâche — premier pas livré en 1.3.1 :
  le banc de rejeu nourrit Formula Lab et le routeur, et Best-of-N compare des moteurs sur une vraie tâche

### Benchmarks publics
- Suite de benchmarks pour comparer WorkPilot AI à d'autres frameworks (SWE-bench, HumanEval…)
- Tableau de bord public des résultats

### Self-Healing avancé
- Réponse aux incidents multi-services (runbooks automatiques)
- Prédiction proactive des incidents
- Intégration avec plateformes d'observabilité supplémentaires

---

## 🌅 Long terme (vision)

### Agents proactifs en continu
- Premier pas livré en 1.3.1 : les **automatisations** créent une carte quand une issue est
  étiquetée, quand la CI passe au rouge ou à heure fixe — toujours une carte visible, jamais une
  action en silence
- WorkPilot AI devient un **collègue permanent** qui :
  - Surveille votre projet en continu
  - Propose des améliorations sans qu'on lui demande
  - Corrige les bugs détectés avant même que vous les remarquiez
  - Maintient la doc à jour automatiquement
  - Alerte en cas de dérive architecturale

### Apprentissage inter-projets (opt-in)
- Avec consentement explicite, partager les apprentissages **anonymisés** entre instances
- Base de connaissances communautaire qui profite à tous

### Personnalisation profonde
- Fine-tuning de modèles spécifiques à votre codebase
- Prompts générés automatiquement à partir de l'historique de votre équipe
- Détection de style de code et application automatique

### Environnements complets en un clic
- Créer une stack de dev complète (DB, cache, queues, services) depuis une description
- Déploiement automatique vers cloud providers (AWS, GCP, Azure, Fly.io, Render…)

---

## 💬 Comment influencer la roadmap ?

### Voter pour des fonctionnalités
Les issues GitHub taggées `feature-request` sont ordonnées par nombre de 👍. Votez pour celles qui vous intéressent !

### Proposer de nouvelles idées
1. **Discussions GitHub** — lancez une idée ouverte
2. **Issue avec template Feature Request** — proposition structurée
3. **Discord** — discussions informelles

### Contribuer
Le meilleur moyen d'accélérer une feature = la coder et la proposer en PR. Voir [Contribuer](Contributing.fr).

---

## 📮 Se tenir informé

- 📢 [Releases](https://github.com/krovomi/WorkPilot-AI/releases) — notes de version détaillées
- 📰 [Discussions Announcements](https://github.com/krovomi/WorkPilot-AI/discussions/categories/announcements)
- 💬 [Discord](https://discord.gg/KCXaPBr4Dj) — canaux `#changelog` et `#roadmap`
- 📹 [YouTube @AndreMikalsen](https://www.youtube.com/@AndreMikalsen) — démos et tutoriels

---

## 🔁 Mises à jour de cette page

Cette page est mise à jour après chaque release majeure. La version « vivante » des priorités reste les [Milestones GitHub](https://github.com/krovomi/WorkPilot-AI/milestones) et le backlog public.
