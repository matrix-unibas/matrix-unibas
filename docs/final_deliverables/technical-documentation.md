# Technical Documentation

MARVIN (Matrix Academic Real-time, Versatile Instant-messaging Network): a self-hosted Matrix server for the DMI, University of Basel, as an alternative to Discord.

- Production: `https://matrix.dmi.unibas.ch` (VM `dmi-matrix.dmi.unibas.ch`, managed by ITS)
- Server repository (this stack): https://github.com/matrix-unibas/matrix-unibas. On the VM in `/MARVIN/matrix-unibas`; all commands below run in `server/` unless noted
- Admin bot repository (maubot plugin: code, tests, releases with `.mbp` and handbook PDFs): https://github.com/matrix-unibas/adminBot ("bot repo" below). Commands: §5

## 1. Architecture

One Docker Compose stack (`server/docker-compose.yml`, project `marvin`) behind the host nginx, which terminates TLS.

| Service (container) | Image | Listens on | Purpose |
|---|---|---|---|
| `postgres` (`matrix-postgres`) | `postgres:16-alpine` | Docker network only | DBs `synapse`, `maubot`, `userbots` (volume `postgres_data`) |
| `synapse` (`matrix-synapse`) | `element-hq/synapse:${SYNAPSE_IMAGE_TAG}` | `127.0.0.1:8008` | Homeserver. Data in `server/data/` |
| `element` (`matrix-element`) | `vectorim/element-web:${ELEMENT_IMAGE_TAG}` | `127.0.0.1:8080` | Web client, config `element/config.json` |
| `maubot` (`matrix-maubot`) | `maubot:${MAUBOT_IMAGE_TAG}` | `127.0.0.1:29316` | Trusted bots incl. the admin bot (`@adminbot`) |
| `userbots` (`matrix-userbots`) | same tag as `maubot` | Docker network only (`http://userbots:29316`) | Professors' bots, isolated (own DB role, no port) |
| `nginx-admin` (`matrix-admin-nginx`) | `nginx:alpine` | `127.0.0.1:8443` | Maubot UI over SSH tunnel, self-signed cert |
| `coturn` (`matrix-coturn`) | `coturn/coturn:latest` | host network, `3478` tcp/udp, `49152-49200/udp` | STUN/TURN for 1:1 calls |
| `livekit` (`matrix-livekit`) | `livekit/livekit-server` | `127.0.0.1:7880`, `7881/tcp`, `50000-50200/udp` | SFU for MatrixRTC group calls |
| `lk-jwt-service` (`matrix-lk-jwt`) | `element-hq/lk-jwt-service:latest` | `127.0.0.1:8090` | Mints LiveKit tokens for Matrix users |

Public routes (host nginx, `server/nginx/matrix.conf`):

| Path | Target | Note |
|---|---|---|
| `/` | Element | |
| `/_matrix`, `/_synapse/client`, `/.well-known/matrix` | Synapse | 50 MB upload limit; media paths get a sandbox CSP |
| `/_synapse/admin` | Synapse | Only from `131.152.0.0/16` and `10.0.0.0/8` (uni/VPN), else 403 |
| `/_matrix/maubot/plugin/adminbot/` | maubot | Admin bot signup/reset pages only, 10 req/min/IP. Maubot UI/API stay internal |
| `/guide` | `server/www/guide.html` | User guide |
| `/marvin.png` | `server/www/` | |
| `livekit.matrix.dmi.unibas.ch` `/sfu/get`, `/healthz` → lk-jwt; `/` → LiveKit | | WebSocket |

Key settings (`server/homeserver.yaml.template`): federation off, registration off (`enable_registration: false`), user consent (Terms and Conditions) required, media deleted after 30 days, 50 MB upload limit, TURN and MatrixRTC (MSC4143/4222/4140) enabled.

## 2. Repository layout

```
docs/                     Journal, project description, ITS auth checklist, this doc
server/
  docker-compose.yml      the stack
  .env.example            all variables (copy via create_env.sh)
  create_env.sh           creates .env with random secrets
  setup.sh                renders configs, bootstraps signing key, starts stack
  postgres-init.sh        DB/role setup, ONLY on a fresh Postgres volume
  backup.sh / restore.sh  backup and restore
  homeserver.yaml.template          -> data/homeserver.yaml
  maubot/config.yaml.template       -> maubot/config.yaml
  userbots/config.yaml.template     -> userbots/config.yaml
  coturn/turnserver.conf.template   -> coturn/turnserver.conf
  livekit/livekit.yaml.template     -> livekit/livekit.yaml
  element/config.json     static Element config (not a template)
  consent_templates/en/   Terms pages: <version>.html, success.html
  nginx/matrix.conf       host nginx vhost (symlinked into /etc/nginx)
  nginx/admin.conf        nginx-admin container (maubot UI)
  www/                    static files
  docs/                   older step-by-step guides (superseded by this document)
```

**Config model:** never edit rendered files. Edit the template or `.env`, run `./setup.sh`, restart the affected container. Rendered files, `.env`, `data/`, certs, plugins and backups are git-ignored (the repo is public).

## 3. Setup (fresh install)

### 3.1 VM prerequisites

- Docker + Compose, `git`, `openssl`, `envsubst` (gettext-base), `curl`, `rsync`; your user in the `docker` group, sudo.
  ```bash
  sudo usermod -aG docker $USER    # log in again afterwards
  ```
- DNS `matrix.dmi.unibas.ch` (and `livekit.matrix.dmi.unibas.ch`) → VM. TLS cert for these names in `/etc/ssl/matrix.dmi.unibas.ch.{fullchain,privkey}.pem` (issued and renewed by ITS via ALIS `wsym_letsencrypt`, DNS-01).
- Enough disk: repo and data on `/MARVIN` (500 GB LV). Docker images and the Postgres volume are still in `/var/lib/docker` (`/var` = 46 GB).
- Firewall on the VM (ufw is not managed by ALIS) and at the uni perimeter (ITS ticket):
  ```bash
  sudo ufw allow 3478/tcp; sudo ufw allow 3478/udp
  sudo ufw allow 49152:49200/udp   # coturn relay
  sudo ufw allow 7881/tcp          # LiveKit TCP fallback
  sudo ufw allow 50000:50200/udp   # LiveKit media
  ```
- ALIS (ITS Ansible) manages the base system, the host nginx package, Postgres 18 on the host (unused by us), the HTTP→HTTPS `redirect` site and certs. 

### 3.2 Install

```bash
sudo mkdir -p /MARVIN && cd /MARVIN
git clone https://github.com/matrix-unibas/matrix-unibas.git && cd matrix-unibas/server
./create_env.sh          # generates .env with random secrets
vim .env                 # check SERVER_NAME (PERMANENT), image tags, ports
echo "HOST_UID=$(id -u)" >> .env; echo "HOST_GID=$(id -g)" >> .env   # owner of data/, keeps plain `docker compose up` working
./setup.sh               # signing key, configs, self-signed admin cert, starts the stack
docker compose ps
curl -sf http://localhost:8008/health    # OK
```

Host nginx (vhost is a symlink to the repo file, so `git pull` updates it):

```bash
sudo ln -s /MARVIN/matrix-unibas/server/nginx/matrix.conf /etc/nginx/sites-available/matrix.dmi.unibas.ch.conf
sudo ln -s /etc/nginx/sites-available/matrix.dmi.unibas.ch.conf /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

First server admin:

```bash
docker compose exec synapse register_new_matrix_user -c /data/homeserver.yaml -a http://localhost:8008
```

### 3.3 Admin bot

The admin bot runs in the main `maubot`. Professors' bots run in `userbots`, which the admin bot manages on its own. The repo already provides the Postgres plugin DB, the pinned maubot image, the backups, the nginx route for the signup pages and the `userbots` container with its own Postgres role. Only these manual steps remain:

1. Matrix account (server admin, the bot needs the admin API). Keep the password in the team password manager:
   ```bash
   docker compose exec synapse register_new_matrix_user -c /data/homeserver.yaml -u adminbot -a http://localhost:8008
   ```
2. Maubot client (maubot admin = user `admin`, password `MAUBOT_ADMIN_PASSWORD`, server `http://localhost:29316`; then homeserver `matrix.dmi.unibas.ch` with the bot's username and password):
   ```bash
   docker exec -it matrix-maubot python3 -m maubot.cli login
   docker exec -it matrix-maubot python3 -m maubot.cli auth --update-client
   ```
   In the maubot UI (§6.1), open the client and turn on **autojoin** (the bot only acts in DMs).
3. Verify: maubot UI → client → *Generate recovery key* → *Verify* → paste the key.
4. Plugin: upload the `.mbp` from the latest bot release (maubot UI, `+` next to Plugins).
5. Instance: ID **`adminbot`** (fixed, the nginx route uses it), type `ch.unibas.dmi.marvin.adminbot`, primary user `@adminbot:matrix.dmi.unibas.ch`.
6. Audit room: create a private room, invite the bot, copy the room ID (Element: room settings → Advanced).
7. Instance config (maubot UI → instance `adminbot`):

```yaml
admins:
  - "@your.name:matrix.dmi.unibas.ch"    # full Matrix IDs, quoted
audit_room: "!roomid:matrix.dmi.unibas.ch"
signup:
  public_base_url: https://matrix.dmi.unibas.ch/_matrix/maubot/plugin/adminbot
  login_url: https://matrix.dmi.unibas.ch
user_bots:
  enabled: true
  maubot_url: http://userbots:29316
  username: adminbot
  password: "<USERBOTS_ADMIN_PASSWORD>"
  homeserver_url: http://synapse:8008
  require_approval: true
  max_per_professor: 3
```

- `admins`/`professors` take full Matrix IDs, quoted (a leading `@` or `!` is a YAML error unquoted). A bare localpart never matches, and the bot silently ignores that user.
- At startup the bot runs a self-check, marks its own account as a bot (exempt from the Terms) and lifts its own rate limit. Failures go to the audit room; a passing `userbots` check is silent.

Check:
- The audit room shows the self-check; a DM `!whoami` answers with your roles; a non-admin gets no answer.
- `docker port matrix-userbots` prints nothing (no published port).
- End to end: a non-admin test professor (`!admin prof add @test.prof:matrix.dmi.unibas.ch`) sends `!bot create echo` + an `.mbp`, an admin approves it, the bot answers `!ping` in a room, then `!bot delete echo`. Admins' own requests are approved automatically, so test with a non-admin.

## 4. Usage

| Who | How |
|---|---|
| Users | `https://matrix.dmi.unibas.ch` (Element Web) or any Matrix client with homeserver `https://matrix.dmi.unibas.ch`. Must accept the Terms on first use (link in the client), otherwise messages are blocked. Keep both the bot's reset code (account recovery) and Element's recovery key (message history). |
| Accounts | No self-registration. Created by admins (Ketesa) or via admin bot signup links. Lost password: admin bot `/recover` page with the reset code. |
| Professors / TAs | DM the admin bot (`@adminbot`): courses, rooms, invites, signup links, exercise groups, templates, own bots. Start with `!help`. Commands: §5. |
| Calls | 1:1 calls via coturn, unreliable (sometimes work). Group calls (Element Call/LiveKit): backend deployed, but disabled in `element/config.json` (`element_call.disable: true`), see §9. |

## 5. Admin bot commands

DM `@adminbot`. The bot reacts with 🤖 when it starts on a command. `!help <command> [<sub>]` (or `!<command> help`) explains one command with an example. Students can only use `!help` and `!password`, the bot ignores everything else from them. Commands marked ✔✔ show a plan first and only run after `!confirm <code>`.

**Who:** everyone = every user; all = everyone the bot knows; staff = course owner and TAs; prof = professors; owner = course owner; admin = bot admins (`admins` in the instance config, may do everything).

| Command | Who | What |
|---|---|---|
| `!help [<command> [<sub>]]` | everyone | overview or details |
| `!whoami` | all | your roles and courses |
| `!confirm <code>` / `!cancel` | all | run / drop the pending plan (or stop waiting for a file) |
| `!password` | everyone | link to set a new password (1 h), sessions stay |
| `!password code` | everyone | new reset code for `/recover`, old one stops working |
| `!course create <code> "<title>" [--semester HS26] [--template <name>]` | prof | new course space with rooms |
| `!course list` | all | your courses |
| `!course info <code>` | staff | staff, rooms, numbers, link |
| `!course ta add\|remove <code> @user` | owner | appoint/remove a TA |
| `!course archive <code> [--kick-students] [--dry-run]` ✔✔ | owner | read-only for students, `[Archiv]` prefix |
| `!course rollover <code> <semester>` | owner | same layout and staff for a new semester |
| `!room add <code> "<name>" [--private] [--topic "..."]` | owner | add a room |
| `!room remove <code> "<room>"` | owner | take a room out of the course |
| `!invite <code> [--dry-run]` + email list ✔✔ | staff | invite existing users, signup links for new ones |
| `!roster sync <code> [--remove] [--dry-run]` + email list | staff | compare the course with a list (`--remove` ✔✔) |
| `!signup new <email> [course]` | prof, staff | one signup link (TAs: with course) |
| `!signup list [course]` | staff | unused links |
| `!signup renew\|revoke <email\|@user>` | staff | replace / invalidate open links |
| `!signup guest <email> <name> [course]` | admin | link for a guest without unibas address |
| `!signup reset @user` | admin | password-reset link (24 h), logs out all sessions |
| `!groups create <code> <n>` ✔✔ | staff | n private exercise group rooms |
| `!groups assign <code> [--auto]` + CSV `email,group` ✔✔ | staff | put people into groups |
| `!groups post <code>` + CSV `group,message` or `email,message` ✔✔ | staff | one message per group/student |
| `!template export <code> [<name>]` / `!template export --saved <name>` | owner / prof | save a course layout, get the YAML |
| `!template import <name> [--global]` + YAML | prof (`--global`: admin) | load a layout |
| `!template list` / `!template delete <name> [--global]` | prof | list / delete templates |
| `!bot create <name>` + `.mbp` | prof | request a bot (admin approval) |
| `!bot update <name>` + `.mbp` | prof | new plugin version |
| `!bot list [@owner]` | prof | your bots (admin: all, or one owner's) |
| `!bot info\|start\|stop <name>` | prof | status / start / stop |
| `!bot config <name>` | prof | get the config; as reply to a `.yaml`: replace it |
| `!bot delete <name>\|all [@owner]` ✔✔ | prof | remove bot(s), lock the account(s) |
| `!admin prof add\|remove\|list [@user]` | admin | professor allowlist |
| `!admin audit [n]` | admin | last n audit entries |
| `!admin bots pending\|show <id>\|approve <id>\|reject <id> [reason]\|disable-all` | admin | bot requests, code review, kill switch |

Admins can use every `!bot` command on other professors' bots: `<name>`, `@owner:server <name>` or `@bot.<owner>.<name>:server`.

- **Web pages** (`https://matrix.dmi.unibas.ch/_matrix/maubot/plugin/adminbot/...`): `signup` (from a signup link; shows a reset code that must be typed back in), `recover` (username + reset code → new password; logs out all sessions; 5 wrong codes lock it for a day).
- **Instance config defaults** (`base-config.yaml` in the bot repo; edit in maubot UI → instance `adminbot`): email domains `unibas.ch`, `stud.unibas.ch`; signup links valid 14 days; min. password length 12; existing users are invited, new users force-joined; TA power level 50.
- **Logs:** `docker logs matrix-maubot 2>&1 | grep "reached the bot"` (latency per command).
- **New bot version:** push a tag `v<version>` in the bot repo (CI builds the `.mbp`, a pre-release), test it on the test node, then upload the same `.mbp` in the maubot UI.
- **Handbooks** (PDF, for professors/TAs and technical): attached to the latest bot release.

## 6. Administration

### 6.1 Tools

| Tool | Access |
|---|---|
| Ketesa (Synapse admin UI): users, rooms, media, tokens | On your laptop, in uni network/VPN: `docker run --rm -p 8080:8080 ghcr.io/etkecc/ketesa:latest` → `http://localhost:8080`, homeserver `https://matrix.dmi.unibas.ch`, log in as server admin. Use Chrome/Brave. |
| Maubot UI (main maubot) | `ssh -L 8443:localhost:8443 <unibas-user>@dmi-matrix.dmi.unibas.ch` → `https://localhost:8443/_matrix/maubot/`, user `admin`, password `MAUBOT_ADMIN_PASSWORD` from `.env`. Chrome/Brave (self-signed cert). |
| Admin bot | DM `@adminbot`: `!admin ...`, `!bot ...`. Audit log in the audit room. |
| Synapse admin API | `curl -H "Authorization: Bearer <admin token>" http://127.0.0.1:8008/_synapse/admin/...` on the VM (token: Element → Settings → Help & About) |

### 6.2 Common tasks

| Task | Command / action |
|---|---|
| Status, logs | `docker compose ps`; `docker compose logs -f --tail 100 <service>` |
| Restart a service | `docker compose restart <service>` |
| Apply config change | edit template/`.env` → `./setup.sh` → `docker compose restart <service>` |
| Change Element config | edit `element/config.json` → `docker compose restart element` |
| Change host nginx | `git pull` → `sudo nginx -t && sudo systemctl reload nginx` |
| Deploy repo changes | `cd /MARVIN/matrix-unibas && git pull`, then the rows above. On "unable to unlink ... Permission denied": `sudo chown "$(id -u):$(id -g)" server/maubot server/userbots server/*/config.yaml.template`, pull again (`setup.sh` gives them back to uid 1337) |
| Create user | Ketesa, or admin bot signup link, or `docker compose exec synapse register_new_matrix_user -c /data/homeserver.yaml http://localhost:8008` (`-a` = server admin) |
| Deactivate/lock user, reset password, make admin | Ketesa |
| Mark a manual bot account as bot (exempt from Terms) | `curl -X PUT -H "Authorization: Bearer <token>" -H "Content-Type: application/json" -d '{"user_type":"bot"}' http://127.0.0.1:8008/_synapse/admin/v2/users/@<bot>:matrix.dmi.unibas.ch` |
| Add trusted bot (main maubot) | §6.6 |
| Professor bots | Requests appear in the audit room. `!admin bots pending`, `!admin bots show <id>` (code, diff, static check), `!admin bots approve <id>` / `reject <id> [reason]`. Kill switch: `!admin bots disable-all`. Off: `user_bots.enabled: false` |
| Grant professor role | `!admin prof add @user:matrix.dmi.unibas.ch` |
| Update Terms | add `consent_templates/en/<new>.html`, set `user_consent.version` in `homeserver.yaml.template` → `./setup.sh && docker compose restart synapse`. All users must agree again |
| Update an image | change `*_IMAGE_TAG` in `.env` → `./backup.sh` → `./setup.sh`. `maubot` and `userbots` always share `MAUBOT_IMAGE_TAG` (checked against v0.6.0). Read the Synapse release notes before upgrading |

### 6.3 Backup and restore

```bash
./backup.sh                          # -> server/backup/synapse_backup_<ts>.tar
./restore.sh backup/synapse_backup_<ts>.tar   # asks "yes", restarts services
```

- Contents: `pg_dump` of `synapse`, `maubot`, `userbots`; `userbots/plugins/` (only copy of professors' plugins); `data/media_store`, signing key, `homeserver.yaml`.
- Keeps only the newest backup (`KEEP_BACKUPS=1` in `backup.sh`). Backups stay on the VM and are **not scheduled** (no cron job on the VM). To schedule, e.g. crontab (`crontab -e`): `0 3 * * * /MARVIN/matrix-unibas/server/backup.sh >> /MARVIN/backup.log 2>&1`.
- Backups contain all access tokens (incl. the admin bot's server-admin token) and password hashes: treat them like `.env`.
- Restore loses everything after the backup. Keep `.env` safe separately: it is not in the backup.

### 6.4 Reset

```bash
docker compose down -v      # -v deletes the Postgres volume: ALL data
sudo rm -rf data maubot/plugins userbots/plugins
./setup.sh                  # new signing key, empty DBs (postgres-init.sh runs again)
```

Deleting only `data/` is not enough: an old `postgres_data` volume keeps its old password and Synapse fails with `password authentication failed`.

### 6.5 Secrets and database roles

All in `server/.env` (mode 600). Never change `USERBOTS_CRYPTO_PICKLE_KEY` (breaks all professor bots' crypto) or `SERVER_NAME` (bound to user IDs and the signing key). `POSTGRES_PASSWORD` only takes effect on a fresh volume (else change it in Postgres too). A secret added to `.env.example` later must be appended to an existing `.env` by hand (`create_env.sh` refuses to overwrite it), e.g. `echo "NEW_SECRET=$(openssl rand -hex 32)" >> .env`.

`postgres-init.sh` only runs on a fresh volume. On an existing volume, create the `userbots` role and database by hand (before the container starts, never with `docker compose down -v`):

```bash
set -a; source .env; set +a
docker compose exec -T postgres psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -v ON_ERROR_STOP=1 \
  -v userbots_pw="$USERBOTS_DB_PASSWORD" -v main_db="$POSTGRES_DB" <<'EOSQL'
CREATE ROLE userbots LOGIN PASSWORD :'userbots_pw' NOSUPERUSER NOCREATEDB NOCREATEROLE NOREPLICATION;
CREATE DATABASE userbots OWNER userbots;
REVOKE CONNECT, TEMPORARY ON DATABASE :"main_db" FROM PUBLIC;
REVOKE CONNECT, TEMPORARY ON DATABASE maubot FROM PUBLIC;
REVOKE CONNECT, TEMPORARY ON DATABASE postgres FROM PUBLIC;
EOSQL
./setup.sh
```

Why the own role: professor plugins run unsandboxed and can read their maubot's config and DB connection. With the superuser they could read Synapse's DB (all tokens) and the admin bot's token. Check: `docker compose exec -T postgres psql -U userbots -d maubot -c 'select 1'` must fail with "does not have CONNECT privilege".

### 6.6 Trusted bots (main maubot)

Only plugins you trust: maubot plugins aren't sandboxed, so any plugin in the main maubot can read the admin bot's server-admin token. Professors' bots never go here (they use `!bot create`).

1. Get the plugin `.mbp` (release, or build it with `mbc build`; public plugin list: plugins.mau.bot) and upload it in the maubot UI (`+` next to Plugins).
2. Create the bot's Matrix account (Ketesa or `register_new_matrix_user`, §6.2).
3. Create the client:
   ```bash
   docker exec -it matrix-maubot python3 -m maubot.cli login                  # maubot user admin, server http://localhost:29316
   docker exec -it matrix-maubot python3 -m maubot.cli auth --update-client   # homeserver matrix.dmi.unibas.ch, bot's username/password
   ```
4. Mark the account as a bot (§6.2), otherwise the Terms block its messages.
5. Verify: maubot UI → client → *Generate recovery key* → *Verify* → paste the key.
6. Instance: `+` next to Instances, choose the client as primary user and the plugin as type.
7. Invite the bot to a room and try a command.

## 7. Where to extend

| Goal | Where |
|---|---|
| Synapse behaviour (rate limits, retention, upload size, registration) | `server/homeserver.yaml.template`; new secrets → `.env.example`, `create_env.sh`, `required_vars` in `setup.sh` |
| New service | `docker-compose.yml` (bind to `127.0.0.1`), template + render line in `setup.sh`, route in `nginx/matrix.conf`, rendered file in `.gitignore`, data in `backup.sh`/`restore.sh` |
| SSO login (unibas IdP, OIDC) | Either Synapse's own `oidc_providers` in `homeserver.yaml.template` (callback `/_synapse/client/oidc/callback`, already routed by nginx) or Matrix Authentication Service (new container, nginx routes). Client ID/secret from ITS go into `.env`. Discovery URLs: QA `https://idp-q.unibas.ch/auth/oauth2/realms/root/realms/unibasel/.well-known/openid-configuration`, PROD the same with `idp.unibas.ch`. Test against QA first. Bot accounts keep password login |
| Element look and features | `server/element/config.json` |
| Terms text | `server/consent_templates/en/` |
| Admin bot features | adminBot repo (build `.mbp`, upload in maubot UI) |
| Trusted bots | main maubot (§6.6) |
| Untrusted / professor bots | only through the admin bot → `userbots` |

## 8. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Synapse restarts: `Permission denied ... signing.key` | `HOST_UID`/`HOST_GID` missing in `.env` → set to owner of `data/`, `docker compose up -d` |
| Synapse/maubot: `password authentication failed` | old Postgres volume, see §6.4 |
| `setup.sh` hangs at "Waiting for ..." | a container restarts: `docker compose ps`, `docker compose logs <service>` |
| Element stuck syncing, `ERR_CERT_COMMON_NAME_INVALID` | vhost uses the wrong cert; must be `matrix.dmi.unibas.ch.fullchain.pem` |
| Bot sends nothing | account not `user_type: bot` (Terms block it), §6.2 |
| `!whoami` no answer | `admins` holds a localpart instead of the quoted full Matrix ID |
| Encrypted DM from a bot can't be decrypted | fixed in admin bot 1.1.0; old DMs recover after key rotation |
| Ketesa/maubot UI fail in Firefox/Safari | use Chrome/Brave |
| Ketesa 403 | not in uni network/VPN |
| Calls connect without audio/video | ufw/perimeter ports (§3.1), `allowed-peer-ip` in coturn template, uni firewall filters STUN by content (§9) |
| userbots keeps restarting | `userbots` role/database missing → §6.5 |
| Admin bot can't log in to userbots (401 in audit room) | `user_bots.password` ≠ `USERBOTS_ADMIN_PASSWORD`, or `userbots/config.yaml` rendered before the variable existed → `./setup.sh && docker compose restart userbots` |
| Admin bot: "points at THIS maubot – refusing" | `user_bots.maubot_url` must be `http://userbots:29316` |
| `backup.sh` fails on `userbots` | `userbots` database missing → §6.5 |

## 9. Known issues

- **Calls** are experimental: 1:1 calls are unreliable (the uni firewall filters STUN by content), group calls are disabled.
- **No OIDC login** for now, only local accounts (§7).
- **Backups** are not scheduled and stay on the VM (§6.3).
- **No monitoring** of our own for now; the VM monitoring via ALIS was sufficient so far.
