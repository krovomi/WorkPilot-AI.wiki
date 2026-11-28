# Sécurité

Laisser des agents IA exécuter des commandes et modifier votre code nécessite un **modèle de sécurité robuste**. Voici comment WorkPilot AI protège votre machine, votre code et vos credentials.

---

## 🛡 Le modèle de sécurité en 3 couches

```
┌─────────────────────────────────────────────────┐
│   Couche 3 — Allowlist dynamique de commandes    │
│   (seules les commandes adaptées à la stack)     │
├─────────────────────────────────────────────────┤
│   Couche 2 — Restrictions filesystem             │
│   (opérations limitées au répertoire projet)     │
├─────────────────────────────────────────────────┤
│   Couche 1 — Sandbox OS                          │
│   (commandes bash en isolation)                  │
└─────────────────────────────────────────────────┘
```

---

## 🔒 Couche 1 — Sandbox OS

Chaque commande exécutée par un agent passe par un **subprocess contrôlé** :
- Variables d'environnement **sanitizées** (pas d'exposition de secrets hors scope)
- Timeout par défaut (empêche les commandes qui traînent)
- Capture stdout/stderr sans interprétation directe du shell
- Pas de héritage de file descriptors sensibles

Depuis la **1.3.1**, ces commandes tournent dans un vrai **bac à sable de l'OS** : bubblewrap sous
Linux, Seatbelt sous macOS. Les commandes de la boucle WorkPilot et des CLI OpenCode, pi et
Gemini (ACP) y sont confinées :
- écritures limitées au worktree de la tâche ;
- clés SSH, jetons et fichiers d'identifiants de la personne cachés ;
- réseau limité aux hôtes du provider et aux registres de paquets, par un proxy filtrant qui nomme
  ce qu'il refuse (hôtes supplémentaires : `WORKPILOT_SANDBOX_HOSTS`).

Claude Code et Codex gardent leur propre bac à sable, signalé comme tel. Sans bac à sable possible
(Windows, Ubuntu avec AppArmor restrictif), la carte le dit au lancement ;
`WORKPILOT_SANDBOX=required` refuse alors de démarrer, `off` le désactive.

---

## 📁 Couche 2 — Restrictions filesystem

Toutes les opérations d'écriture / suppression / renommage sont **confinées au répertoire projet**.

### Ce qui est contrôlé
- Création / modification de fichiers
- Suppression
- Déplacement
- Création de dossiers

### Validation des chemins
- Les chemins relatifs sont **résolus** vers un chemin absolu
- Si le chemin résolu **sort du répertoire projet** → refus immédiat
- La traversée (`../../`) est bloquée par le validateur
- Utilisation obligatoire de `core.platform.joinPaths()` plutôt que de concat manuel

---

## 📋 Couche 3 — Allowlist dynamique

`apps/backend/security/` maintient une **liste blanche de commandes** autorisées.

### Détection de stack
Au démarrage, WorkPilot AI analyse votre projet et détecte :
- Le(s) langage(s) utilisé(s)
- Les outils de build (Vite, Webpack, Cargo…)
- Les frameworks de test (pytest, vitest, jest…)
- Les gestionnaires de packages (npm, pnpm, uv, poetry, cargo…)

### Allowlist adaptative

| Stack détectée | Commandes autorisées |
|----------------|----------------------|
| **Node.js** | `node`, `npm`, `pnpm`, `npx`, `yarn`, `biome`, `eslint`, `tsc`, `vite`, `vitest`, `jest`, `playwright` |
| **Python** | `python`, `python3`, `pip`, `uv`, `poetry`, `pytest`, `ruff`, `black`, `mypy` |
| **Rust** | `cargo`, `rustc`, `rustup`, `cargo-test` |
| **Go** | `go`, `gofmt`, `golangci-lint` |
| **Universel** | `git`, `ls`, `cat`, `grep` (en lecture), `find`, `echo` |

### Commandes toujours bloquées
Peu importe la stack :
```
rm -rf /          dd              mkfs           fdisk
shutdown          reboot          halt           poweroff
mkuser            userdel         chown -R /     chmod 777 /
curl | bash       wget | sh       eval           iptables
```

### Ajouter des exceptions
Via `Paramètres → Sécurité → Allowlist personnalisée`, vous pouvez :
- Ajouter des commandes supplémentaires (avec justification)
- Retirer des commandes jugées trop permissives
- Définir des regex de blocage

---

## 🪝 Hooks de sécurité

Le Claude Agent SDK utilise des **hooks** qui s'exécutent **avant** et **après** chaque appel d'outil :

| Hook | Rôle |
|------|------|
| `PreToolUse` | Valide la commande contre l'allowlist |
| `PostToolUse` | Enregistre le résultat, détecte les anomalies |
| `FileWrite` | Valide le chemin cible, empêche les écrasements |
| `BashExecute` | Sanitize les arguments, applique les timeouts |

En cas de refus, l'agent reçoit un message d'erreur explicite et peut adapter son plan.

---

## 🔑 Gestion des credentials

### Stockage OS natif
Les credentials sensibles ne sont **jamais stockés en clair** :

| OS | Service |
|----|---------|
| macOS | Keychain |
| Windows | Credential Manager |
| Linux | libsecret / kwallet |

### Multi-profils
Plusieurs comptes (Claude, OpenAI, etc.) peuvent coexister sans conflit. Chaque profil a son propre espace sécurisé.

### Rotation automatique
`token-refresh.ts` surveille l'expiration des tokens OAuth et les **rafraîchit automatiquement** avant échéance. Vous n'avez pas à vous authentifier à chaque session.

### Validation d'input
Tous les inputs utilisateur (noms de profil, URLs d'endpoints custom, commandes…) sont **validés et sanitizés** avant usage.

### Aucun secret dans l'interface (1.3.1)
L'interface sait qu'une clé ou un jeton est configuré, jamais sa valeur : le processus principal
renvoie un masque, et les tests de connexion aux providers tournent dans le processus principal.
Seule la page de l'application atteint un handler IPC ; un chemin reçu de l'interface doit être
dans un projet enregistré ou un dossier choisi dans une boîte de dialogue, et un chemin d'outil ou
du backend saisi dans les réglages est vérifié avant d'être exécuté.

### Âge des clés d'API (1.3.4)
Réglages > Comptes dit depuis quand chaque clé d'API est enregistrée et suggère de la renouveler
après 90 jours. Une clé enregistrée avant la 1.3.4 reste « date inconnue ».

---

## 🧩 Ce que l'agent ajoute et ce qu'il lit (1.3.4)

### Garde contre les paquets inventés
Un agent peut ajouter une dépendance qui n'existe pas, et quelqu'un peut la publier ensuite pour
faire installer son code (*slopsquatting*). Après l'approbation de la QA, la porte `deps-exist`
cherche chaque paquet ajouté à un manifeste sur son registre public (npm, PyPI, NuGet,
Maven/Gradle, Cargo, Go, Composer, pub, RubyGems). Un paquet inconnu renvoie le QA fixer le
remplacer ; un nom à une frappe d'un paquet populaire avertit. Un flux privé déclaré, un registre
qui ne répond pas ou le mode hors-ligne strict donnent « inconnu », jamais un blocage.
`WORKPILOT_DEPENDENCY_GUARD=0` coupe la garde.

### Épinglage des outils MCP
La description d'un outil MCP est lue par le modèle et jamais montrée : un serveur peut y cacher
des instructions, ou changer ses outils après coup. Les outils de chaque serveur MCP personnalisé
sont épinglés par l'empreinte de ce que lit le modèle. Un outil ajouté ou une description modifiée
attend votre approbation dans Outils des agents → serveurs MCP, l'ancienne description à côté de
la nouvelle ; une description qui ressemble à une consigne cachée demande une confirmation
explicite. Les agents ne peuvent pas écrire `.workpilot/mcp-pins.json`.

### Contenu externe
Le garde d'injection est mesuré sur 51 charges connues, rejouées en CI : une issue, une PR ou un
commentaire de revue qui s'adresse à l'agent, lui demande un secret, un push sans revue ou un
script distant, ou cache sa consigne (lettres espacées, caractères d'aspect latin, octets
échappés) est signalé dans le journal de la spec. Ce que pointe la fonction « Pointer » dans
l'aperçu d'une tâche part comme une donnée, jamais comme une consigne, et aucun script n'est
ajouté à la page.

### Recettes exécutées
Une recette de worktree (`.workpilot/worktree.toml`) ou un vérificateur de preuves ne tourne
qu'une fois approuvé tel quel dans Réglages du projet, depuis le projet et jamais depuis la
branche de la tâche ; les commandes sont des listes d'arguments, sans shell. Les agents ne
peuvent pas modifier la recette.

---

## 🏢 Mode serveur (1.3.4)

- Un canal du flux en direct ne s'ouvre qu'aux membres de son projet, dans leur organisation ;
  le jeton d'un run n'ouvre que le canal de ce run.
- Un run démarre avec un environnement construit : aucune variable propre au serveur (clé des
  jetons, clé des secrets, base de données, mail) n'arrive à un agent.
- Chaque run est confiné par Landlock à son clone, au dossier de son projet et à son dossier
  temporaire (Linux 5.13 ou plus ; `WORKPILOT_RUN_ISOLATION=off` pour un déploiement où chacun
  peut tout lire).
- Un jeton de tâche n'atteint que le projet de sa carte, ne modifie que cette carte, dure quelques
  heures et est révoqué dès que la carte est terminée ; les écritures faites par `/mcp` sont
  inscrites dans l'audit avec la tâche qui les a faites.

---

## 🧱 Isolation par worktree

Le cœur de la sécurité opérationnelle : **tout se passe dans un worktree git isolé**.

```
mon-projet/
├── .git/
├── src/                    # ← main (intouchée)
└── .worktrees/
    └── workpilot-ai/       # ← agents travaillent ici
        ├── src/            # copie modifiable
        └── .git/...        # lien vers .git/worktrees/
```

**Conséquences positives :**
- Votre branche principale **ne peut pas être cassée** par une tâche en cours
- Si quelque chose tourne mal → `--discard` supprime le worktree, `main` est intacte
- Vous pouvez faire tourner plusieurs tâches en parallèle sans interférence
- Git préserve l'historique normal (pas de modifications ad-hoc de `.git/`)

---

## 📦 Intégrité des releases

Toutes les releases publiées sur GitHub incluent :

- **Checksums SHA256** pour vérifier l'intégrité des binaires téléchargés
- **SBOM CycloneDX** (`workpilot-sbom.cdx.json`) : les paquets npm et Python de la version (1.3.4)
- **Attestation de provenance** pour chaque fichier publié :
  `gh attestation verify <fichier> --repo krovomi/WorkPilot-AI` (1.3.4)
- **Scans VirusTotal** publiés en commentaire de release
- **Builds reproductibles** (dans la mesure où les toolchains le permettent)

### Vérifier un téléchargement
```bash
# Linux/macOS
sha256sum WorkPilot-AI-1.3.4-linux-x86_64.AppImage
# Comparer avec la valeur publiée sur la page de release

# Windows PowerShell
Get-FileHash WorkPilot-AI-1.3.4-win32-x64.exe -Algorithm SHA256
```

---

## 🌐 Confidentialité des données

### Ce qui est envoyé au fournisseur IA
- Les **prompts** (qui incluent potentiellement du code de votre projet)
- Les **résultats d'outils** (stdout de commandes, contenu de fichiers lus)

### Ce qui n'est jamais envoyé
- Vos **credentials** OS (ils restent dans le Keychain)
- Les **fichiers en dehors** du scope de la tâche
- Les **secrets** détectés dans `.env`, `.git`, `node_modules/` (filtrés par défaut)

### Filtrage de secrets
`apps/backend/security/secret_scanner.py` scanne les fichiers avant envoi et **redacte** :
- Clés API détectées par pattern
- Connection strings (DB, Redis…)
- Tokens JWT
- Contenu de `.env*`

### Mode local-first
Pour un contrôle total, combinez :
- **Ollama** comme fournisseur IA (modèles locaux)
- **Graphiti avec embeddings locaux**
- **Désactivation** des intégrations cloud (GitHub, Linear, etc.)

→ Aucune donnée ne sort jamais de votre machine.

---

## 📸 Instantanés, score de confiance et arrêt d'urgence

Ces gardes fonctionnent de la même façon avec tous les providers (SDK Claude, Codex, Copilot, OpenCode, pi, agents ACP, OpenAI, Google, modèles compatibles et locaux) et toutes les stacks.

- **Instantanés et retour arrière** — avant chaque session d'agent (planification, codage, QA), le worktree de la tâche est enregistré comme un commit git caché ; les fichiers ignorés (`node_modules`, `bin`, `obj`, `.venv`…) ne sont pas copiés. La carte d'une tâche en pause liste ses instantanés et en restaure un après confirmation ; l'état remplacé est gardé comme instantané lui aussi.
- **Score de confiance** — chaque session démarre à 100 et chaque anomalie le fait baisser : chemin hors du projet ou dans le système (−30), suppression de masse (−25), commande dangereuse (−20), accès à un secret ou à l'historique git (−20), accès réseau, configuration de sécurité modifiée… Au seuil de pause (40 par défaut) ou en dessous, la tâche se met en pause et une notification dit pourquoi ; au seuil d'arrêt (20) ou en dessous, la session est arrêtée et son instantané restauré. La carte affiche le score et ce qui l'a fait baisser.
- **Mode d'écriture restreint** — l'agent n'écrit que dans les chemins listés (les fichiers de la tâche restent modifiables) ; les limites par session plafonnent le nombre de fichiers écrits, le plus gros fichier, etc.
- **Coupe-circuit** — un agent qui fait cinq fois le même appel d'outil avec les mêmes arguments et obtient le même résultat, sans modifier de fichier, est mis en pause ; la carte nomme l'outil.
- **Arrêter tous les agents** — le bouton rouge au pied du menu tant qu'une tâche tourne (Ctrl+Maj+.) met en pause chaque tâche en cours, à reprendre depuis sa carte.
- **Budgets de coût** — un budget du projet par période et un plafond par tâche sont vérifiés avant chaque session d'agent ; la tâche se met en pause à son plafond (« Relever et reprendre » sur la carte), et une tâche qui dépense sans terminer de sous-tâche est mise en pause elle aussi.

Réglages : **Sécurité et performance → Détection d'anomalies** (seuils et ce qui fait baisser le score) et **Bac à sable** (instantanés, mode d'écriture, limites). Conception : [agent-safety.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/agent-safety.md), [agent-kill-switch.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/agent-kill-switch.md), [cost-budgets.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/cost-budgets.md).

![Réglages du bac à sable](https://raw.githubusercontent.com/krovomi/WorkPilot-AI/develop/.github/assets/screenshots/sandbox.png)

### Une microVM par tâche (en option)

Coupée par défaut, dans **Paramètres → Sandbox** : chaque tâche peut tourner dans une microVM Docker Sandboxes (`sbx`) avec son propre noyau et son moteur Docker, seul son worktree monté et le réseau fermé à la liste autorisée. Les CLI d'agent y tournent avec les clés propres à sbx, les Paramètres montrent l'état de sbx, et la VM est purgée avec le worktree. C'est aussi ce qui isole les commandes d'un agent sous Windows 11. Conception : [os-sandbox.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/os-sandbox.md).

### Niveaux d'approbation des pull requests

Chaque pull request reçoit un niveau lu sans modèle, d'après son type, les couches et chemins sensibles touchés, sa taille, sa CI et la revue croisée : **N0** et **N1** fusionnent seules une fois tout vert, **N2** et **N3** attendent une personne. Les niveaux commencent en observation ; la section `approvals` de `workpilot.policy.yaml` ne peut que les durcir, et le bac à sable de la tâche et les hôtes refusés comptent parmi les faits. Les PR Dependabot et Renovate passent par une **voie express** du même moteur, sans tâche ni modèle : une PR N0 verte fusionne à la tête jugée, seulement quand l'interrupteur est mis. Conception : [approval-tiers.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/approval-tiers.md), [express-lane.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/architecture/express-lane.md).

---

## 🎛 Paramètres de sécurité

Dans l'application : **Paramètres → Sécurité et performance**

| Page | Contenu |
|------|---------|
| Garde-fous des agents | Les règles que les agents respectent avant Write / Edit / Bash, sur tous les providers, enregistrées dans `.workpilot/guardrails.json` ; `workpilot.policy.yaml` du dépôt et votre fichier global ajoutent les leurs |
| Détection d'anomalies | Activation, seuils de pause et d'arrêt du score de confiance, limites de détection (suppression de masse, erreurs répétées, rafale d'écritures), barème des anomalies |
| Bac à sable | Instantané avant chaque session, restauration automatique, nombre d'instantanés gardés, mode d'écriture normal ou restreint, chemins autorisés, limites par session |

---

## 🧾 Audit et traçabilité

Le **Workflow Logger** enregistre toutes les actions sensibles avec :
- Trace ID par tâche
- Timestamp précis
- Agent source
- Commande exécutée
- Résultat (succès/échec)
- Fichiers touchés

Fichiers de logs :
```
logs/
├── workflow.log          # log principal
├── security.log          # events de sécurité (refus, alertes)
└── audit.jsonl           # format JSON pour ingestion SIEM
```

---

## 🐛 Signaler une vulnérabilité

Si vous découvrez une faille :

1. **Ne pas** la divulguer publiquement
2. Envoyer un mail à l'adresse de sécurité du projet (voir `docs/SECURITY.md`)
3. Inclure :
   - Description détaillée
   - PoC (proof of concept)
   - Version affectée
   - Impact estimé

Une réponse initiale est envoyée sous 72 h en général.

Voir [SECURITY.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/SECURITY.md) pour le processus complet.

---

## ✅ Bonnes pratiques utilisateur

- Utilisez la **branche develop** comme base (pas `main`) — déjà configuré par défaut
- Examinez toujours le diff **avant** de fusionner
- Activez la **confirmation avant écriture** pour les projets sensibles
- Utilisez **plusieurs profils IA** pour éviter les rate limits — pas pour contourner les quotas
- Gardez le **Claude Code CLI à jour** : `pnpm update -g @anthropic-ai/claude-code`
- Surveillez `logs/security.log` si des alertes apparaissent

---

## Prochaine étape

➡️ [Personnalisation — thèmes, langues, raccourcis](Customization.fr)
