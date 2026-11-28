# Fonctionnalités avancées

WorkPilot AI regorge de fonctionnalités pour les utilisateurs qui veulent aller plus loin. Cette page présente les plus puissantes.

---

## 🛰 Mission Control

Le **Mission Control** est un **dashboard multi-agents** inspiré des salles de contrôle NASA. C'est l'outil de choix quand vous faites tourner **plusieurs agents en parallèle** sur des projets multiples.

### Ce que vous y trouvez
- **Grille d'agents** — chaque cellule = un agent actif, couleur selon statut
- **Metrics en temps réel** par agent : tokens, durée, progression
- **Chain-of-thought live** — le raisonnement de l'agent en streaming
- **Fichiers modifiés** — diff en cours par agent
- **Budget cumulé** avec alertes si dépassement
- **Timeline globale** — voir l'évolution du parallélisme
- **Contrôles** : pause, resume, reprioriser, annuler

### Cas d'usage
- Lancer 5 tâches en parallèle sur 5 worktrees différents
- Surveiller un batch de 20 PR Reviews automatiques
- Voir l'état d'un Self-Healing en cours sur plusieurs incidents simultanés

### Vagues d'exécution
Mission Control regroupe les specs du backlog et de la file en vagues qui ne partagent aucun fichier, d'après leurs plans et ce que leurs worktrees ont déjà modifié, quelle que soit la langue (un manifeste de dépendances ou un lockfile pèse plus). Il montre le plan vague par vague, l'ordre de merge, les paires les plus risquées, les cycles de dépendances et une spec qui dérive hors de son plan ; **Exécuter dans l'ordre optimal** lance chaque vague par le démarrage habituel des tâches, chacune avec son provider, dans la limite des tâches parallèles du projet, et replanifie le reste à chaque vague. Aucun modèle n'est appelé. Conception : [execution-waves.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/execution-waves.md).

### Mode Essaim
Quand **Paramètres → Mode Essaim** est actif, les sous-tâches que le plan permet de mener côte à côte sont construites en même temps, chacune dans son propre worktree, et fusionnées dans la branche de la tâche après chaque vague ; une sous-tâche en conflit revient au codeur de la tâche. Conception : [swarm.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/swarm.md).

---

## 🎮 Arena Mode

**Comparez plusieurs modèles IA côte à côte** sur la même tâche.

### Fonctionnement
1. Créez une spec
2. Cliquez sur **« Lancer en Arena »**
3. Sélectionnez les modèles à comparer (Claude Opus, Claude Sonnet, GPT-4, Gemini, Grok, Ollama local…)
4. Chaque modèle s'exécute **en parallèle** dans son propre worktree
5. Les résultats s'affichent **côte à côte** :
   - Temps d'exécution
   - Tokens consommés
   - Qualité du diff
   - Tests qui passent
6. **Votez** pour le meilleur — les votes enrichissent une base d'apprentissage qui vous guide dans vos futurs choix de modèle

### Utilité
- Choisir le bon modèle pour un type de tâche
- Négocier un budget IA en montrant des comparaisons chiffrées
- Tester un nouveau modèle sans risquer un projet

---

## 👥 Pair Programming

Mode de **programmation en binôme** avec une IA participante.

- Dans une salle, **Inviter l'IA** ajoute WorkPilot IA, qui répond à chaque message avec le fournisseur et le modèle choisis pour la page (tous les providers)
- Elle lit la conversation et le fichier de la salle, choisi dans le projet ouvert
- Un bloc de code qu'elle propose s'affiche comme **suggestion** sur ce fichier, sans rien écrire
- La salle dit qu'elle reste sur cet ordinateur
- Sur un projet du serveur, un message du chat d'équipe qui mentionne `@ia` reçoit une réponse de l'IA, marquée 🤖, calculée par l'app de son auteur avec le fournisseur de sa page Insights

---

## 🩺 Self-Healing

WorkPilot AI peut **détecter et résoudre automatiquement** les incidents de CI/CD et de production.

### Trois agents spécialisés

#### `incident_cicd_analyzer`
- **Surveille** : résultats de CI (GitHub Actions, GitLab CI, Azure Pipelines)
- **Réagit** : crée une spec de correction, exécute le pipeline, commit le fix
- **Cas typique** : test flaky, build cassé après merge, breaking change dans une dépendance

#### `incident_proactive_analyzer`
- **Surveille** : alertes en continu (Sentry, Datadog, PagerDuty)
- **Anticipe** : détecte les patterns récurrents, propose un fix avant l'escalade
- **Cas typique** : pic d'erreurs sur un endpoint précis après un déploiement

#### `incident_production_responder`
- **Surveille** : incidents critiques (P0/P1)
- **Agit** : coordonne rollback ou correction d'urgence avec PR prioritaire
- **Cas typique** : API down, augmentation des 500 dans les dernières minutes

### Activation
**Paramètres → Intégrations → Self-Healing** : connectez Sentry, Datadog, PagerDuty, puis activez les agents souhaités.

---

## 📺 App Emulator

**Prévisualisez votre application directement dans le Kanban**.

### Comment
- Chaque tâche en **Human Review** ou **AI Review** a un bouton **Preview** (icône écran)
- Le clic lance votre app **dans le worktree isolé**
- Emulator embarqué (Chromium + Chrome DevTools MCP)
- Navigation, clics, captures directement depuis l'UI WorkPilot

### Utilité
- Valider **visuellement** une feature avant merge
- Comparer le rendu dans deux worktrees (Arena visuelle)
- Tests de régression visuelle automatiques

---

## 🎬 Agent Replay & Debug

**Rejouez** une session d'agent pour comprendre ses décisions.

### Fonctionnalités
- **Timeline navigable** — avancer / reculer dans la session
- **File diffs** — état du code à chaque étape
- **Breakpoints** — arrêtez-vous à des points précis
- **Token heatmap** — où l'agent a consommé le plus de tokens
- **Export** de session pour partage/debug

Particulièrement utile pour :
- Comprendre pourquoi une tâche a échoué
- Former une équipe à l'usage de l'IA
- Debugger un prompt système

---

## 🧠 Decision Logger

**Visualisation en temps réel** des arbres de décision des agents.

- Chaque décision est un nœud (ex : « choisir pytest vs unittest »)
- Les options envisagées sont les branches
- Le raisonnement (pros/cons) est affiché en latéral
- Une fois le choix fait, la branche prise est surlignée

Idéal pour **auditer** les décisions IA dans un contexte réglementé.

---

## 🎓 Learning Mode

Mode éducatif avec **explication étape par étape** des décisions.

- Ralentit volontairement les agents pour permettre la lecture
- Chaque action est **commentée** : pourquoi ceci, pourquoi pas cela
- Quizzes optionnels pour valider la compréhension
- Parfait pour les **nouveaux venus** ou les équipes qui adoptent l'IA

---

## 🔮 Conflict Predictor

**Détecte à l'avance** les conflits git potentiels entre worktrees actifs.

- Analyse les diffs en cours dans chaque worktree
- Identifie les fichiers touchés par plusieurs agents
- Alerte avant fusion plutôt qu'au moment du merge
- Propose une stratégie de résolution (réordonnancement, refactor en amont, etc.)

---

## 📊 Performance Profiler

**Profilage piloté par IA** de votre code.

- Instrumente automatiquement les fonctions critiques
- Exécute des benchmarks
- Identifie les **hotspots** (CPU, mémoire, I/O)
- Propose des **optimisations** avec preuves de gain potentiel
- Stacks supportées : Python (cProfile), Node (clinic, 0x), Java, Go (pprof)

---

## 🌐 Browser Agent

**Agent autonome de navigation**, pour :
- Tests E2E générés automatiquement
- Régressions visuelles (comparaisons de captures)
- Scraping de docs techniques (pour enrichir le contexte)
- QA manuel automatisé

S'appuie sur **chrome-devtools-mcp** (29 outils).

---

## 📏 Multi-Repo Orchestration

**Coordonnez des changements** qui s'étalent sur plusieurs dépôts.

- Sélectionnez plusieurs repos
- Créez une **spec transverse** (ex : « renommer `getUser` en `fetchUser` dans tous les services »)
- L'agent `multi_repo_planner` ordonnance les changements (back avant front, etc.)
- Chaque repo est traité dans son worktree + sa PR
- Coordination des merges pour éviter les breaking changes

---

## 🧬 Code Migration

**Migrations à grande échelle** pilotées par IA :
- Framework → framework (React → Solid, Express → Fastify)
- Version → version (Python 2→3, Node 16→22, Django 4→5)
- Librairie → librairie (Redux → Zustand, Enzyme → React Testing Library)
- ORM → ORM (Sequelize → Prisma)

L'agent connaît les **breaking changes** documentés et les applique par phases avec tests.

Depuis la 1.4.0, la page analyse le projet, montre la stack source détectée et le plan, puis crée
une tâche Kanban qui fait la migration dans un worktree isolé : plus de migration annoncée « en file
d'attente » qui ne s'exécutait jamais.

La page affiche désormais le plan qu'elle a fait : la stack détectée, la cible (la dernière stack
nommée dans la phrase : « de React vers Vue » vise Vue), si le plan est connu, son risque, ses phases
et ses étapes ; la tâche Kanban créée depuis la page les reçoit dans sa description. Une stack dont
le framework reste est planifiée par ses langages (une app React passée de JavaScript à TypeScript,
un service Java converti en Kotlin).

![Migration de code](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/code-migration.png)

---

## 🎨 Import Design (refait en 1.4.0)

Transformez une **capture d'écran, un export Figma, un wireframe ou une photo de tableau** en
composants de la stack du projet, détectée dans ses manifestes : React, Next.js, Vue, Nuxt, Angular,
Svelte, Blazor, HTML + CSS, React Native, Flutter, SwiftUI, Jetpack Compose, .NET MAUI, WPF / WinUI
ou Avalonia.
- Six étapes visibles en direct : vision, design tokens, spec, code, tests visuels, écriture
- Les zones reconnues sont dessinées sur l'image ; la vision passe par l'abonnement Claude quand
  aucune clé n'est configurée
- Rien n'est écrit dans le projet avant votre relecture ; les fichiers relus s'écrivent en un clic
- Un résultat d'exemple, sans réponse de l'IA, est signalé comme tel

---

## 🧩 Visuel vers Code (1.3.4)

Dessinez une **architecture** en graphe de nœuds, puis faites-la construire :
- Chaque bloc est une carte (rôle, nom, technologie), reliée aux autres par des connecteurs qui
  portent leur relation et une phrase écrite d'après les deux blocs, modifiable
- **Mes briques** : vos propres blocs (nom, rôle, couleur, icône, technologie, description),
  réutilisables dans toutes les architectures ; leur description part dans la spec de build
- Huit thèmes de canvas, et chaque couleur réglable à la main
- Toutes les stacks, dont un bloc « Application mobile » (Flutter, React Native, Swift, Kotlin,
  .NET MAUI, Ionic), Nuxt, Tauri, FastAPI, Quarkus, Ktor, Laravel, Symfony, Ruby on Rails

**Cohérence de toute l'architecture (1.4.0)** :
- La relation d'une connexion se choisit dans une liste adaptée aux deux blocs et à leurs stacks
  (gRPC, SignalR, MassTransit, EF Core, AMQP, FCM / APNs…) ou se saisit librement
- Chaque paire de blocs est un lien attendu, ou refusée avec sa raison et le bloc à intercaler ;
  une flèche à l'envers se retourne d'un clic, « Relier quand même » reste possible
- Les technologies incompatibles sont signalées (Celery sur Kafka, PostgreSQL dans une app mobile…)
- Le panneau « Points d'attention » relève les défauts de tout le schéma (base partagée entre
  microservices, cycles, blocs isolés…), et la barre d'état dit si l'architecture est cohérente

---

## 🏆 Prompt Optimizer

**Analyse et améliore vos prompts** pour obtenir de meilleurs résultats IA.

- Audit des prompts système (votre `CLAUDE.md` ou équivalent)
- Détection d'ambiguïtés, redondances, instructions contradictoires
- Suggestions de reformulation
- A/B testing de prompts avec Arena Mode

---

## 📈 Smart Estimation

**Estimation automatique** de la complexité et de l'effort avant de lancer une tâche.

- Analyse de la spec + historique du projet
- Produit une estimation en **complexité** (SIMPLE / STANDARD / COMPLEX)
- Estimation de **coût** par fournisseur IA
- Prévision de **durée approximative**

(Pas d'estimation fine en heures — les durées dépendent trop des aléas IA.)

---

## 🕹 Code Playground

**Sandbox intégré** pour tester des snippets sans quitter l'application.
- Supporte Python, JavaScript/TypeScript, Rust, Go
- Exécution isolée (pas d'accès à votre projet)
- Persistance des snippets
- Import/export

---

## 🏙 Pixel Office

**Visualisation ludique** de vos agents sous forme d'un bureau animé (pixel art) — chaque agent est un personnage qui se déplace d'un poste de travail à l'autre selon son activité.

Purement décoratif, mais rend le multi-agents plus digeste visuellement.

---

## 🔁 Learning Loop

Système d'**apprentissage analytique** continu :
- Analyse les sessions passées
- Identifie les patterns de réussite/échec
- Ajuste les prompts et les choix de modèles
- Produit des rapports périodiques (« votre QA échoue 3× plus sur les features touchant la DB — pensez à enrichir le contexte »)
- **Règles apprises des revues** (1.3.4) : un commentaire de revue que le suivi de PR a corrigé, ou le retour donné en rejetant un plan, devient une règle candidate ; une fois adoptée dans votre formulation, chaque phase des builds suivants la reçoit
- Une règle candidate se **mesure sur le banc de rejeu** avant d'être adoptée : chaque moteur rejoue vos cartes sans elle puis avec elle, et une seule régression suffit à la déconseiller

---

## 🧪 Formula Lab

**Estimation pré-dev** du coût et du taux de succès pour chaque combinaison **Fournisseur × Modèle × Effort de raisonnement**, *avant* de lancer une tâche.

- Compare des dizaines de combinaisons dans un tableau triable
- Coûts en euros, **calibrés sur votre historique réel** (mesuré / calibré / heuristique)
- Passe optionnelle « Affiner avec l'IA » sur les meilleures formules
- Recherche de modèles, catalogue de prix à jour
- Applique une formule d'un clic (provider + modèle + effort par phase)

Idéal pour **négocier un budget** ou choisir la config la moins chère qui tient l'objectif de qualité.

---

## 🔥 Hot-Swap LLM & contrôle d'exécution

Reprenez la main sur une tâche **pendant** son exécution.

- **Hot-Swap LLM** — changez de fournisseur, de modèle ou d'effort de raisonnement **au prochain tour** ; le contexte est rejoué sur le nouveau moteur (fluide en Codage ; interruption + reprise en Planification/Validation)
- **Pause & Reprise** — suspendez une tâche et reprenez plus tard, contexte intégralement préservé, éventuellement sur un autre fournisseur
- **Refaire une phase** — relancez à la demande la Planification, le Codage ou la Validation sans repartir de zéro
- **Flow de revue PR-first** — revue humaine guidée avec checklist DoD souple, « Valider et clore », et **abandon réversible** d'une tâche

---

## 🧮 Mode code

Au lieu d'un appel d'outil par tour, un agent peut écrire un court script. Pour les providers de la boucle WorkPilot, `run_script` lance un seul script JavaScript sous Node (sans `process`, `require`, `fetch` ni `eval`) et chaque appel qu'il fait repasse par les mêmes contrôles qu'un appel direct. Pour une tâche Claude, dans son worktree et dans les terminaux d'agent, le REPL de Claude Code peut être activé. Coupé par défaut ; les Paramètres proposent coupé, auto ou activé, et une tâche ou une seule phase peut choisir. Conception : [code-mode.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/code-mode.md).

---

## ⚖️ Consensus Arbiter

Quand plusieurs agents émettent des avis divergents (par ex. un scan **sécurité** vs une revue **QA**), l'arbitre de consensus les **réconcilie en un verdict unique** et met en évidence les conflits fichier par fichier, plutôt que de laisser l'utilisateur trancher à l'aveugle.

---

## 🎓 Agent Coach

Un coach qui **analyse votre usage réel** (coût, modèles, latence) reconstruit depuis l'historique des exécutions et propose :
- des modèles moins chers à qualité équivalente
- de meilleurs niveaux d'effort par phase
- des ajustements de prompt par agent

---

## 🌱 Carbon Profiler

Estime l'**énergie consommée (kWh)** et l'**empreinte carbone** de vos exécutions d'agents, agrégées par tâche et par modèle, à partir d'un registre alimenté à chaque session (avec backfill de l'historique).

---

## 🩺 Flaky Test Detective

Exécute la suite de tests du projet plusieurs fois et repère les tests **instables** (qui passent puis échouent sans changement de code).

- Détecte la commande de test (.NET, pytest, Vitest, Jest avec jest-junit, Maven, Gradle, Go) et l'exécute le nombre de fois choisi, avec la sortie TRX ou JUnit (1.3.4)
- Montre chaque exécution pendant qu'elle tourne et garde les rapports dans `.workpilot/flaky-tests/`
- Lit aussi les rapports **JUnit XML** et **.NET TRX** déjà présents ; liste à part les tests qui échouent à chaque exécution
- Un projet du serveur exécute ses tests sur le serveur

---

## 🚀 Release Coordinator

Orchestre la **préparation des releases** : vérification de l'état de préparation, génération du changelog et coordination des montées de version.

---

## 🖥 Mode serveur multi-utilisateurs

Déployez WorkPilot AI de façon **centralisée** pour une équipe :
- Authentification **JWT** / **Microsoft Entra**, hachage argon2
- **Claims** et attribution par utilisateur, gestionnaire d'exécutions partagé
- **Inscription sur invitation** : modèle d'invitation, envoi SMTP, acceptation publique rate-limitée
- Portail d'administration des invitations

Depuis la 1.3.4, **toutes les features sont partagées** sur un projet du serveur, et ce qu'une
personne ajoute, modifie ou supprime est visible des autres en direct : tableau, Roadmap,
Idéation, Insights, contexte du projet, changelog, analyses, issues et pull requests GitHub,
issues et merge requests GitLab, revues IA, automatisations. Les organisations sont isolées ;
rôles et permissions, groupes d'utilisateurs et administrateurs règlent qui fait quoi. Chacun
pose ses propres jetons. Les runs tournent sur le serveur, chacun confiné à son projet.

**Collaboration d'équipe** : la barre du tableau montre qui est sur le projet et ouvre un chat
d'équipe (réponses, recherche, mentions `@nom`) ; une carte prise porte le nom de la personne, et
une modification qui croise celle d'un coéquipier propose les deux versions au lieu d'écraser.

**Le Kanban dans vos autres apps d'IA** : le serveur MCP `workpilot-board` répond aussi en HTTP
(`<serveur>/mcp`) avec un jeton d'accès personnel créé dans Réglages → Accès MCP au serveur.

Activé via `WORKPILOT_SERVER_MODE`. Guide d'exploitation (déploiement, TLS, sauvegarde, mise à
jour, quotas, audit) : [`docs/server-operations.md`](https://github.com/krovomi/WorkPilot-AI/blob/main/docs/server-operations.md).

---

## 📱 App mobile (iOS et Android)

Une app Expo (`apps/mobile`) qui se connecte au serveur d'équipe : on choisit son organisation,
on ouvre un projet et on suit son Kanban en direct. Depuis le téléphone : créer une carte (moteur,
images, dictée), lire sa spec et ce que le build a changé, démarrer, approuver ou arrêter une
phase, approuver un plan depuis sa notification, ouvrir la PR ; tableau de bord, sessions,
Insights, Roadmap, idées, GitHub et GitLab, contexte, jetons personnels, administration et
invitations. Le jeton reste dans le Keychain ou le Keystore, l'app peut se verrouiller, et le
serveur vérifie chaque droit comme pour l'app de bureau.

---

## 🧭 Piloter l'agent pendant qu'il travaille (1.3.4)

- **Guidage** — sans mettre la tâche en pause, un message écrit dans l'onglet Sous-tâches, l'app
  mobile ou la CLI (`python run.py --spec 001 --steer "…"`, `--steer-subtask` pour viser une
  sous-tâche) entre dans le prompt de la prochaine session du coder ou du QA fixer ; la tâche dit
  quelle session l'a reçu.
- **Pointer un élément** — dans l'onglet Émulateur, « Pointer » active le sélecteur d'éléments des
  DevTools : cliquez sur un bouton, un titre ou une carte, écrivez quoi changer. La session suivante
  reçoit l'élément, son image, son chemin dans la page, son style et les fichiers qui le rendent
  probablement (React, Angular, Vue, Svelte, Blazor, Razor Pages, Twig, Blade, ERB…).
- **Revue guidée** — le diff sous-tâche par sous-tâche, avec la description du planner comme
  explication, puis les commits qu'aucune sous-tâche n'a enregistrés et ce qui n'est pas encore
  commité ; fichiers hors plan, code déplacé et remarques QA signalés. Aucun modèle n'est appelé.
  Chaque ligne se **commente** : les commentaires ouverts partent au fixer avec « Demander des
  corrections », et un commentaire est marqué traité quand le diff a changé ses lignes, pas quand
  le modèle le dit ; vous seul le résolvez.
- **Tâches empilées** — une tâche qui attend un prérequis part de sa branche ; sa PR ne montre que
  son propre diff, « Mettre à jour » la rebase, et « Passer sur <base> » la remet sur la base une
  fois le prérequis fusionné. Avec `gh stack`, les deux PR sont liées en pile.
- **Point périodique** — avec `WORKPILOT_TASK_DIGEST_HOURS`, un build long envoie un point régulier
  (sous-tâches terminées, ce qui tourne, ce qui est bloqué et pourquoi) sur les canaux de
  notification configurés.
- **Tâches multi-dépôts** — le bouton « Multi-dépôts » du Kanban ordonne les dépôts (bibliothèques
  et API d'abord), ouvre une carte par dépôt et la lance quand la précédente a passé la QA.

---

## ✅ Prouver avant la PR (1.3.4)

- **`tests-bite`** — une fois la QA approuvée, WorkPilot plante quelques fautes simples dans les
  seules lignes que la tâche a écrites et lance les tests du fichier muté, sur toutes les stacks
  (StrykerJS et cargo-mutants quand le projet les a). Une faute que les tests ne voient pas renvoie
  au QA fixer, qui ne peut alors modifier que des tests.
- **`deps-exist`** — les paquets ajoutés existent sur leur registre public (voir
  [Sécurité](Security.fr)).
- **`proof-checks`** — les vérificateurs déclarés dans `[proofs]` de `.workpilot/worktree.toml`
  (Dafny, Lean, Verus, F*…) tournent dans le worktree ; une preuve refusée renvoie le fixer.
- **Recette de worktree** — chaque worktree est préparé pour sa stack avant la première session
  (`npm ci`, `dotnet restore`, `uv sync`, `go mod download`, `cargo fetch`, composer, bundler,
  `flutter pub get`, Gradle, Maven…) ; `.workpilot/worktree.toml` ajoute vos étapes, les fichiers
  ignorés à copier (`.env.local`), un bloc de ports par tâche et un nettoyage.
- **Revue croisée** — après la QA, un second moteur relit le diff contre la spec ; s'il nomme un
  problème bloquant, la PR vous attend.
- **Agent Trace** — quelles lignes l'agent a écrites et avec quel modèle, au format ouvert Agent
  Trace, quel que soit le fournisseur ; la part de l'IA par fichier et dans le corps de la PR.
- **Traçabilité des exigences** — à la fin d'un build, chaque exigence `FR-###` de la spec est reliée
  aux fichiers que ses sous-tâches ont écrits et aux tests qui les couvrent ; le lien reste dans le
  projet après la fusion, et la carte signale les exigences sans test.
- **Dossier de provenance** — à la création de la PR, le dossier de la tâche rassemble qui a écrit
  le code et avec quel modèle, les dépendances ajoutées et leur vérification, un SBOM CycloneDX des
  paquets ajoutés par le diff, les portes passées et le verdict de vérification ; le corps de la PR
  en donne le résumé.
- **Vidéo du scénario et comparaison** — le scénario de vérification est filmé (WebM) et résumé en
  GIF à joindre à la PR ; l'onglet Vérification rejoue aussi le scénario sur la branche de base
  puis sur la tâche et liste ce qui se comporte autrement.

---

## 🟣 Migrations .NET, une version à la fois (1.3.4)

Une tâche Kanban qui nomme .NET 9, 10 ou 11 (ou C# 13, 14, 15) reçoit les procédures de migration
de l'équipe .NET, revues et complétées jusqu'à la RC2 de .NET 11, pour chaque étape entre la
version du projet et celle demandée, dans l'ordre : le planificateur prévoit une étape par
version, la QA vérifie la cible. .NET 8 et 9 ne sont plus supportés après le 10 novembre 2026 :
les procédures le rappellent et visent .NET 10 (LTS) par défaut. Les commandes
`/migrate-dotnet8-to-dotnet9`, `/migrate-dotnet9-to-dotnet10` et `/migrate-dotnet10-to-dotnet11`
n'apparaissent que dans les projets concernés ; les projets WPF, WinUI, MAUI et à
`Directory.Build.props` sont reconnus.

---

## ✂️ Découpage automatique en petites PR (1.4.0)

Une tâche trop grosse pour une PR qu'on relit sans fatigue se découpe d'elle-même :
- Après la planification, le plan est mesuré en **lignes à relire** (code en entier, tests et doc
  pour moitié, fichiers générés et lockfiles pour rien) et comparé au plafond de son type :
  100 pour un correctif urgent, 200 pour un bug ou une montée de version, 300 pour un refactoring,
  400 pour une feature, des tests ou de la doc ; les investigations, spikes et runs ne sont jamais
  découpés. Plafonds réglables dans les paramètres du projet et sur chaque tâche
- La tâche devient des cartes « Partie k/N », une PR chacune. Les parties indépendantes démarrent
  en parallèle ; une partie dépendante démarre dès que celle dont elle dépend a passé la QA,
  empilée sur sa branche
- Quand la PR d'une partie est fusionnée (GitHub, GitLab ou Azure DevOps), la partie passe en
  terminé, les parties empilées dessus sont rebasées sur la branche de base et leur PR reciblée,
  puis la suivante démarre
- Après la QA, la carte mesure son diff réel et affiche « 620 / 400 lignes » quand il dépasse
- Une couleur et une marque écrite par groupe, sur le Kanban, l'app mobile et la forge : titre
  `[Recherche 2/4] API`, étiquette `groupe/<id>` dans la couleur du groupe, section « Groupe de PR »
  qui dit quelle partie relire d'abord. Un clic sur la marque n'affiche que le groupe

Détail : [`docs/architecture/task-split.md`](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/task-split.md).

---

## 🧰 Des outils pour toutes les stacks (1.4.0)

- **Revue de code et refactoring** : code smells et règles de revue pour .NET, Java, Kotlin, Scala,
  Go, Rust, Swift, PHP, Ruby, Dart, C/C++, TypeScript et Python
- **Gardien de régression** : le test s'écrit dans le framework de la stack (pytest, Jest, Vitest,
  JUnit 5, xUnit, NUnit, Go, cargo, PHPUnit, RSpec, Dart, XCTest…)
- **Analyse i18n** : catalogues RESX, ARB, XLIFF, Android, iOS, gettext, Java, Rails et Laravel
- **Train de release** et **snapshots d'environnement** : services et chaînes d'outils .NET, Java,
  Kotlin, Go, Rust, Dart/Flutter, PHP, Ruby, Elixir, Swift, en plus de npm et Python
- **Générateur de pipeline** : GitHub Actions, GitLab CI, Azure Pipelines, Bitbucket et CircleCI
- **Studio de génération de tests** : gaps, unitaires, E2E et TDD en 14 langages, framework lu dans
  les manifestes du langage du fichier
- **Docs et dérive** : couverture par langage, commentaires de doc dans la convention de chaque
  langage (XML doc, KDoc, rustdoc, godoc, Swift, JSDoc, docstring…)
- **Outils CLI** : installation et mise à jour en un clic de Claude Code, Codex, Copilot, Gemini
  CLI, Hermes, OpenCode, Antigravity et pi

---

## Prochaine étape

➡️ [Contribuer au projet](Contributing.fr)
