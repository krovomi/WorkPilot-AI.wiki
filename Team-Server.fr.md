# 👥 Serveur d'équipe

🌐 [English](Team-Server) · **Français**

Un serveur WorkPilot partage les projets d'une équipe : un tableau commun, vu en direct par tous,
des runs qui tournent sur le serveur (chacun ne voit que son projet), des organisations isolées,
des rôles, des groupes, des quotas et un journal d'audit. L'app de bureau, l'app mobile et les apps
d'IA (par MCP) s'y connectent.

> Le guide complet, avec chaque format et chaque exemple :
> [docs/server-guide.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/server-guide.md).
> L'exploitation (TLS, sauvegarde, mise à jour, logs) :
> [docs/server-operations.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/server-operations.md).

## Où l'héberger

Chaque équipe choisit, le code est le même :

| Choix | Pour qui | Adresse dans l'app |
|---|---|---|
| `public` | un VPS ou un serveur avec un nom DNS, équipe répartie | `https://<nom>` (certificat Let's Encrypt automatique) |
| `lan` | une machine du réseau local (serveur de l'entreprise, PC d'un membre) | `http://<IP ou nom de la machine>` |
| `local` | cet ordinateur seul, pour essayer | `http://localhost` |

## Démarrage rapide

Sur l'hôte (Linux avec Docker 23+, ou Docker Desktop sous Windows pour `lan` et `local`) :

```bash
cd deploy
python3 configure.py --hosting lan --host 192.168.1.20   # ou public / local
# ajouter les identifiants du fournisseur de LLM dans .env.server, par exemple
# CLAUDE_CODE_OAUTH_TOKEN=...
docker compose --env-file .env.server up -d --build
docker compose --env-file .env.server exec api \
  python -m server.scripts.create_admin admin@example.com --name "Prénom Nom"
```

`configure.py` écrit `.env.server` (secrets générés une fois, jamais remplacés ensuite), le
`Caddyfile` et l'override du proxy. Ensuite, dans l'app de bureau : l'adresse du serveur, puis le
compte créé.

## Le fichier `.env.server`

Une variable par ligne, `NOM=valeur`, sans guillemets ; `#` pour un commentaire. Extrait :

```bash
WORKPILOT_HOSTING=public
WORKPILOT_PUBLIC_BASE_URL=https://workpilot.example.com
WORKPILOT_PUBLIC_STREAM_URL=wss://workpilot.example.com
CLAUDE_CODE_OAUTH_TOKEN=<jeton>
OPENAI_API_KEY=<clé>
WORKPILOT_ENTRA_TENANT_ID=<tenant>          # connexion Microsoft, facultative
WORKPILOT_SMTP_HOST=smtp.example.com        # e-mail des invitations, facultatif
WORKPILOT_MAX_CONCURRENT_RUNS=6
WORKPILOT_APPROVAL_QUORUM=low=1,medium=1,high=2
```

Ne le committez jamais et gardez-en une copie hors du serveur : il contient la clé qui chiffre les
jetons de chacun.

## Configurer l'équipe

Dans l'app de bureau, menu **Administration** :

- **Organisations** : un espace étanche par équipe ou client ;
- **Invitations** : un lien à usage unique, envoyé par e-mail ou à transmettre, avec le rôle ;
- **Membres**, **Rôles et permissions** : huit rôles intégrés (Owner, Administrator, Maintainer,
  Contributor par défaut, Reviewer, Operator, Analyst, Viewer) et des rôles propres ;
- **Groupes** : un rôle et des projets donnés à plusieurs personnes à la fois ;
- **Quotas** : membres, projets, exécutions simultanées, budget mensuel de tokens ;
- **Audit** : qui a fait quoi, exportable en JSON.

Un projet est un dépôt git que le serveur clone avec sa propre clé SSH
(`git@github.com:equipe/app.git`, `https://…` sans identifiant dans l'URL).

## L'utiliser

- **App de bureau** : écran de connexion au premier lancement (mot de passe, Microsoft, SSO ou
  « J'ai une invitation ») ; depuis le mode local, **Réglages → Serveur d'équipe**. Vos jetons
  GitHub, GitLab, Jira… pour vos runs : **Réglages → Mes jetons sur le serveur**.
- **Mot de passe oublié** : **Mot de passe oublié ?** sur l'écran de connexion (bureau et
  téléphone). Avec SMTP, le lien arrive par e-mail ; sans SMTP, un administrateur de la plateforme
  l'émet depuis **Administration → Membres** (icône de clé) et le transmet. Collez le lien dans
  l'app (**J'ai un lien**) et choisissez le nouveau mot de passe ; il sert une fois, 60 minutes par
  défaut (`WORKPILOT_PASSWORD_RESET_TTL_MINUTES`), et ferme toutes les sessions du compte.
- **Téléphone** : la même adresse ; en `http://`, seulement une IP privée, un nom de machine sans
  point ou en `.local`.
- **Apps d'IA** : **Réglages → Intégrations → Accès MCP au serveur** crée un jeton `wpat_…`, puis
  par exemple
  `claude mcp add --transport http workpilot https://workpilot.example.com/mcp --header "Authorization: Bearer wpat_…"`.
- **API** : `POST /auth/login`, puis `Authorization: Bearer <access_token>` ; projets, cartes,
  runs et administration avec `curl` dans le guide.

## Ce que le serveur garde de l'usage

La consommation de tokens de chacun par run et par job, les jours où il a utilisé le serveur, les
connexions (refusées aussi, avec leur raison, jamais le mot de passe) et les jobs lancés. Jamais
un prompt, du code, un texte tapé ni un nom de fichier. L'**activité par page** (combien de fois
chacun ouvre chaque page) reste désactivée tant qu'un administrateur de l'organisation ne l'active
pas dans **Administration → Usage**, une fois les membres informés ; la désactiver efface les
comptes. Chaque organisation règle combien de temps elle garde la consommation et la présence
(365 jours par défaut, `WORKPILOT_USAGE_RETENTION_DAYS`) et l'activité par page (183 jours,
`WORKPILOT_PAGE_ACTIVITY_RETENTION_DAYS`), de 30 à 3650 jours. La page pour votre registre
RGPD : [docs/server-usage-data.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/server-usage-data.md).

**Administration → Usage → Chiffres** montre ces données sur une période et des filtres
(personne, groupe, projet, provider, modèle) : tokens, coût, part du budget, personnes actives,
tables par personne, modèle et projet, entonnoir d'adoption, causes d'échec, présence ; chaque
table s'exporte en CSV, un nom ouvre la fiche de la personne. Chaque membre est informé une fois
de ce qui est mesuré, et retrouve dans **Paramètres → Mon usage** ce que les administrateurs
voient de lui, avec un export JSON de tout ce qui est gardé. Un administrateur de la plateforme
peut effacer un compte : ses totaux restent, sans nom.

## Le rapport d'usage quotidien

Chaque organisation reçoit par e-mail le rapport de la veille à 9 h (heure de Paris par défaut,
`WORKPILOT_REPORT_TIMEZONE`), en français (`WORKPILOT_REPORT_LANGUAGE`), adressé à ses
propriétaires et administrateurs : consommation et coût, part du budget mensuel, personnes
actives, nouvelles et sans activité, runs, échecs, tâches fusionnées et coût par tâche livrée,
chacun face à la veille et à la moyenne des 7 jours, puis les plus gros consommateurs,
fournisseurs et modèles, les causes des échecs et les alertes de budget à 80 % et 100 %.
**Administration → Usage → Rapport** règle l'heure à la minute, le fuseau, les jours, jusqu'à
20 adresses (une adresse hors de l'organisation est signalée), la langue, les noms ou non, et les
rapports hebdomadaire ou mensuel ; chaque changement est audité. Un rapport ne part qu'une fois,
même après un redémarrage, et demande le SMTP du serveur ; sans lui, il se lit dans l'app.

**Usage → Budgets** ajoute un budget mensuel de tokens à une personne, un groupe ou un projet,
qui bloque ses nouveaux runs une fois épuisé ou alerte seulement ; chaque budget, celui de
l'organisation compris, alerte une fois par mois à 80 % et une fois à 100 %, aux destinataires
du rapport.

## Surveiller le serveur

`GET /admin/platform/health` (administrateurs de la plateforme) dit pourquoi le serveur va bien ou
non : base et révision du schéma, espace disque, file des runs, version, isolation des runs et
tâches périodiques. `GET /metrics` sert les mêmes chiffres au format Prometheus à un collecteur qui
envoie `WORKPILOT_METRICS_TOKEN`, et avec `AUTO_CLAUDE_OTEL_ENDPOINT` chaque requête devient un span
OpenTelemetry nommé d'après sa route. Aucun ne nomme une personne, un projet ni un chemin.

## Dépannage rapide

| Symptôme | Que faire |
|---|---|
| Le lien de mot de passe oublié n'arrive pas | sans SMTP, un administrateur de la plateforme l'émet depuis **Membres** (icône de clé) |
| `docker compose` réclame `POSTGRES_PASSWORD` | ajouter `--env-file .env.server` à chaque commande |
| Le tableau ne se met pas à jour en direct | régler `WORKPILOT_PUBLIC_STREAM_URL` (`wss://<même hôte>`, `ws://` en réseau local) |
| Ajouter un projet échoue | vérifier la clé SSH du serveur et son `known_hosts` |
| Tous les runs échouent aussitôt | l'isolation Landlock ne marche pas sur ce noyau : lire l'erreur du run |
| Lancer répond 402 | budget mensuel de tokens atteint : Administration → Quotas |
