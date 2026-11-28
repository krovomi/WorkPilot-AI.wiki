# 👥 Team server

🌐 **English** · [Français](Team-Server.fr)

A WorkPilot server shares a team's projects: one board everyone sees live, runs that execute on
the server (each one sees only its own project), isolated organisations, roles, groups, quotas and
an audit log. The desktop app, the phone app and AI apps (over MCP) connect to it.

> The full guide, with every format and example (in French):
> [docs/server-guide.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/server-guide.md).
> Operations (TLS, backups, upgrades, logs):
> [docs/server-operations.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/server-operations.md).

## Where to host it

Each team picks; the code is the same:

| Choice | For | Address in the app |
|---|---|---|
| `public` | a VPS or a server with a DNS name, a distributed team | `https://<name>` (automatic Let's Encrypt certificate) |
| `lan` | a machine on the local network (a company server, a member's PC) | `http://<IP or machine name>` |
| `local` | this computer only, to try it | `http://localhost` |

## Quick start

On the host (Linux with Docker 23+, or Docker Desktop on Windows for `lan` and `local`):

```bash
cd deploy
python3 configure.py --hosting lan --host 192.168.1.20   # or public / local
# add the LLM provider's credentials to .env.server, for example
# CLAUDE_CODE_OAUTH_TOKEN=...
docker compose --env-file .env.server up -d --build
docker compose --env-file .env.server exec api \
  python -m server.scripts.create_admin admin@example.com --name "First Last"
```

`configure.py` writes `.env.server` (secrets generated once, never replaced afterwards), the
`Caddyfile` and the proxy override. Then, in the desktop app: the server's address, then the
account you created.

## The `.env.server` file

One variable per line, `NAME=value`, no quotes; `#` for a comment. Excerpt:

```bash
WORKPILOT_HOSTING=public
WORKPILOT_PUBLIC_BASE_URL=https://workpilot.example.com
WORKPILOT_PUBLIC_STREAM_URL=wss://workpilot.example.com
CLAUDE_CODE_OAUTH_TOKEN=<token>
OPENAI_API_KEY=<key>
WORKPILOT_ENTRA_TENANT_ID=<tenant>          # Microsoft sign-in, optional
WORKPILOT_SMTP_HOST=smtp.example.com        # invitation email, optional
WORKPILOT_MAX_CONCURRENT_RUNS=6
WORKPILOT_APPROVAL_QUORUM=low=1,medium=1,high=2
```

Never commit it, and keep a copy off the server: it holds the key that encrypts everyone's tokens.

## Configure the team

In the desktop app, **Administration** menu:

- **Organizations**: one sealed space per team or client;
- **Invitations**: a single-use link, emailed or handed over, with the role;
- **Members**, **Roles & permissions**: eight built-in roles (Owner, Administrator, Maintainer,
  Contributor by default, Reviewer, Operator, Analyst, Viewer) and your own;
- **Groups**: a role and projects given to several people at once;
- **Quotas**: members, projects, concurrent runs, monthly token budget;
- **Audit**: who did what, exported as JSON.

A project is a git repository the server clones with its own SSH key
(`git@github.com:team/app.git`, or `https://…` without credentials in the URL).

## Use it

- **Desktop app**: sign-in screen at first launch (password, Microsoft, SSO or "I have an
  invitation"); from local mode, **Settings → Team server**. Your GitHub, GitLab, Jira… tokens for
  your runs: **Settings → My tokens on the server**.
- **Forgotten password**: **Forgot password?** on the sign-in screen (desktop and phone). With SMTP
  the link arrives by email; without it, a platform administrator issues it from
  **Administration → Members** (key icon) and passes it on. Paste the link in the app (**I have a
  link**) and choose the new password; the link works once, for 60 minutes by default
  (`WORKPILOT_PASSWORD_RESET_TTL_MINUTES`), and signs the account out everywhere.
- **Phone**: the same address; over `http://`, only a private IP, a machine name without a dot or
  ending in `.local`.
- **AI apps**: **Settings → Integrations → MCP access to the server** makes a `wpat_…` token, then
  for example
  `claude mcp add --transport http workpilot https://workpilot.example.com/mcp --header "Authorization: Bearer wpat_…"`.
- **API**: `POST /auth/login`, then `Authorization: Bearer <access_token>`; projects, cards, runs
  and administration with `curl` in the guide.

## What the server keeps about usage

Each person's token use per run and job, the days they used the server, sign-ins (refused ones
too, with their reason, never the password) and the jobs they started. Never a prompt, code,
typed text or file name. **Page activity** (how often each person opens each page) is off until
an organization's administrator turns it on in **Administration → Usage**, once the members are
told; turning it off erases the counts. Each organization sets how long it keeps token use and
presence (365 days by default, `WORKPILOT_USAGE_RETENTION_DAYS`) and page activity (183 days,
`WORKPILOT_PAGE_ACTIVITY_RETENTION_DAYS`), from 30 to 3650 days. The page for your GDPR register:
[docs/server-usage-data.md](https://github.com/krovomi/WorkPilot-AI/blob/develop/docs/server-usage-data.md).

**Administration → Usage → Figures** shows this data over a period and filters (person, group,
project, provider, model): tokens, cost, share of the budget, active people, tables per person,
model and project, the adoption funnel, failure causes and presence; each table exports as CSV,
and a name opens that person's sheet. Each member is told once what is measured, and finds in
**Settings → My usage** what administrators see of them, with a JSON export of everything kept.
A platform administrator can erase an account: its totals stay, without a name.

## The daily usage report

Each organization gets yesterday's report by email at 9:00 (Paris time by default,
`WORKPILOT_REPORT_TIMEZONE`), in French (`WORKPILOT_REPORT_LANGUAGE`), sent to its owners and
administrators: token use and cost, the share of the monthly budget, active, new and dormant
people, runs, failures, merged tasks and cost per delivered task, each beside the day before and
the 7-day average, then the top consumers, providers and models, why runs failed and the budget
alerts at 80 % and 100 %. **Administration → Usage → Report** sets the time to the minute, the
time zone, the days, up to 20 addresses (one outside the organization is flagged), the language,
names or not, and weekly or monthly reports; each change is audited. A report goes once, even
across a restart, and needs the server's SMTP; without it, the report is read in the app.

**Usage → Budgets** adds a monthly token budget to a person, a group or a project, blocking
their new runs once spent or only alerting; each budget, the organization's included, alerts
once a month at 80 % and once at 100 %, to the report's recipients.

## Watching the server

`GET /admin/platform/health` (platform administrators) says why the server is or is not healthy:
database and schema revision, free disk space, the run queue, the version, run isolation and the
periodic jobs. `GET /metrics` serves the same figures in the Prometheus text format to a scraper
that sends `WORKPILOT_METRICS_TOKEN`, and with `AUTO_CLAUDE_OTEL_ENDPOINT` each request becomes an
OpenTelemetry span named after its route. None of them names a person, a project or a path.

## Quick troubleshooting

| Symptom | What to do |
|---|---|
| The forgotten-password link never arrives | without SMTP, a platform administrator issues it from **Members** (key icon) |
| `docker compose` asks for `POSTGRES_PASSWORD` | add `--env-file .env.server` to every command |
| The board does not update live | set `WORKPILOT_PUBLIC_STREAM_URL` (`wss://<same host>`, `ws://` on a local network) |
| Adding a project fails | check the server's SSH key and its `known_hosts` |
| Every run fails at once | Landlock isolation does not work on this kernel: read the run's error |
| Starting answers 402 | monthly token budget reached: Administration → Quotas |
