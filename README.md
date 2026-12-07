# joinfs-teamspeak-docker-stack

Docker Compose stack that combines a **JoinFS Hub**, a **TeamSpeak 3 server**, a
**TS3 Query API** (Flask) that automatically moves pilots to TeamSpeak channels based
on their COM frequency when they connect to the JoinFS hub, and a **Caddy** reverse proxy
that terminates TLS for the WebSocket feed and the API.

```
JoinFS client  →  JoinFS Hub (6112 UDP)

Browser/client →  Caddy (443, TLS)
                       ├── /ws/*  → JoinFS WebSocket (8765)
                       └── /usertochannel, /atcstation, /users, /channels, /channel, /move
                                  → TS Query API (8081)
                                       ↓ ServerQuery (10011)
                                  TeamSpeak 3 (9987 UDP)
```

## Overview

The stack is five containers plus a one-shot bootstrap job:

- **`joinfs`** — [JoinFS](https://joinfs.net) running in hub mode (`--hub --nogui --background`).
  This is the flight-sim networking session pilots connect to. It fires a webhook every time a
  connected aircraft's COM1/COM2 frequency changes (`--comswebhookuri http://tsapi:8081/usertochannel
  --comswebhookmethod PUT`), and also exposes a live WebSocket feed of aircraft data
  (`--websocket --websocketport 8765`) and a `whazzup.txt` feed (`--whazzup`) for external maps/status
  pages. `--hubname`/`--hubdomain` control how the hub appears in JoinFS's public hub list; they are
  unrelated to anything TeamSpeak-side (see [How channel switching works](#how-channel-switching-works)).
- **`tsapi`** (this repo's `tsquery_api/`) — a small Flask service that receives the JoinFS webhook,
  talks to TeamSpeak over the ServerQuery protocol (raw text protocol on TCP port 10011), and moves
  the matching pilot into the TeamSpeak channel for that frequency — creating it if needed.
- **`teamspeak`** — the official TeamSpeak 3 server image. Pilots connect to it with a normal
  TeamSpeak 3 client for voice.
- **`db`** — MariaDB, TeamSpeak's storage backend.
- **`ts3init`** — a one-shot, idempotent job (safe to run on every `up`) that logs in as
  `serveradmin`, grants the "Server Admin" server group the permissions `tsapi` needs (list
  clients/channels, move clients, create/edit channels), creates the static channel tree and sets a
  neutral welcome message — see [Static channels](#static-channels-and-becoming-server-admin).
- **`caddy`** — reverse proxy that terminates TLS on port 443 (auto-provisioning a Let's Encrypt
  certificate for `CADDY_DOMAIN`) and routes `/ws/*` to the JoinFS WebSocket and the tsapi routes
  to `tsapi`. `tsapi` and the JoinFS WebSocket are no longer published directly on the host — see
  [TLS with Caddy](#tls-with-caddy).

## Services

| Container | Image | Purpose |
|---|---|---|
| `teamspeak` | `teamspeak` (official) | TeamSpeak 3 server with MariaDB |
| `db` | `mariadb` (official) | Database for TeamSpeak |
| `tsapi` | `${DOCKERHUB_USERNAME}/joinfs-tsapi` | Flask API — moves TS3 clients by COM frequency |
| `joinfs` | `${DOCKERHUB_USERNAME}/joinfs-console` | JoinFS Hub — fires a webhook on COM change |
| `caddy` | `caddy:2` | TLS reverse proxy for the WebSocket feed and tsapi routes (port 443) |

`joinfs-console`'s source isn't part of this repo — it's built and published from wherever
its own source lives; this repo only consumes the prebuilt image.

## Connecting to TeamSpeak

Pilots/listeners just need a normal TeamSpeak 3 client pointed at this server's public IP or
hostname, port **9987** (default TeamSpeak port, no custom client config needed). There is no
plugin or special setup required on the TeamSpeak client side — channel assignment happens
entirely server-side via `tsapi` reacting to the JoinFS webhook (see below).

---

## Prerequisites

- Docker + Docker Compose plugin (`curl -fsSL https://get.docker.com | sh`)
- A server with a **public IP** and the firewall ports listed below open
- Docker Hub account (only needed if you want to publish your own images)

---

## Setup

### 1. Clone the repo

```bash
git clone git@github.com:joeherwig/joinfs-teamspeak-docker-stack.git
cd joinfs-teamspeak-docker-stack
```

### 2. Create `.env`

```bash
cp .env.example .env
# then edit .env and fill in DB_ROOT_PASSWORD, TS3_SERVERADMIN_PASSWORD, JOINFS_HUB_NAME,
# JOINFS_HUB_DOMAIN (your server's public IP or hostname), and CADDY_DOMAIN (a real domain
# name with DNS already pointing at this server — see TLS with Caddy below)
```

### 3. First boot — retrieve the TeamSpeak admin password

TeamSpeak generates a random `serveradmin` password on its very first start, unless you already
set `TS3_SERVERADMIN_PASSWORD` in `.env` before the first start (recommended — then you can skip
this step). Otherwise, capture the generated password:

```bash
docker compose up -d db teamspeak
sleep 15
docker compose logs teamspeak | grep -i 'password\|token\|serveradmin'
```

You will see something like:

```
password set to 'XXXXXXXXXXXXXXXX'
```

Edit `.env` and set `TS3_SERVERADMIN_PASSWORD` to this value.

> **This step is critical.** If the password is wrong, `tsapi` will log
> `TS3 login failed` and no channel moves will happen.

### 4. Start the full stack

```bash
docker compose up --build -d
```

### 5. Verify

```bash
docker compose ps
docker compose logs tsapi    # must NOT show "TS3 login failed"
docker compose logs joinfs   # look for "Opened UDP port 6112" and "Started hub"
```

Open JoinFS on your PC — your hub should appear in the global hub list.

---

## TeamSpeak ServerQuery — user and permissions

`tsapi` authenticates as `serveradmin` (the built-in TS3 admin account).
This gives it the permissions it needs:

- List clients and channels
- Create and edit channels
- Move clients between channels

**Common login failure causes:**

| Symptom in `docker compose logs tsapi` | Cause | Fix |
|---|---|---|
| `TS3 login failed: error id=520` | Wrong password in `.env` | Re-run step 3 and update `.env`, then `docker compose restart tsapi` |
| `TS3 login failed: error id=3329` | Too many failed logins — TS3 blocked the IP | Wait 5 min or restart `teamspeak`, then `docker compose restart tsapi` |
| Connection refused / timeout | TS3 not ready yet | `docker compose restart tsapi` after TS3 is fully up |

---

## Static channels and becoming server admin

### Static channels

`ts3init` creates these permanent top-level channels, in this order: **UNICOM** (default channel,
topic `122.800`, Opus Voice), FSC_Online, PMDG, Mediumgruppe, Rotwein Gruppe, Widebody,
Erdsichtflieger, Low&Slow, Albatrosse, Segelflieger, Nordost, Troubleshooting, Helikopter,
**Vorstand** (password protected), Englischkurs.

- Channels are matched by name, so re-running creates nothing twice and never edits channels that
  already exist (exception: TeamSpeak's initial "Default Channel" is converted to UNICOM; an existing
  Vorstand channel without a password gets one once).
- A channel you delete on purpose is re-created on the next `docker compose up`.
- The Vorstand password comes from `TS3_VORSTAND_PASSWORD` in `.env` (required).
- UNICOM's topic equals the frequency `122.800`, so JoinFS users tuned to that COM1 frequency are moved
  into UNICOM by tsapi instead of a temporary channel.

### Server title

`ts3init` sets the server title to **fsc-ev.de + JoinFS 🛫** (override with `TS3_SERVER_NAME`). Unlike
the other settings it is enforced on every `docker compose up`, so a title changed in the TeamSpeak
client is reset on the next start.

### Welcome message

Nothing admin-related is shown to connecting users. `ts3init` sets a neutral welcome message
(`TS3_WELCOME_MESSAGE`, default "Welcome to the JoinFS TeamSpeak server.") but only while the server
still has an empty/default one. The serveradmin password and the first-start privilege key appear
only in the container log (`docker compose logs teamspeak`).

### Becoming server admin

Admin rights in the TeamSpeak client (for example to delete channels) come from a one-time
**privilege key**. `ts3init` deletes TeamSpeak's first-start key, so that users aren't prompted for
a key on connect. Generate a new one whenever you need it.

1. On the docker host, in the stack folder, while the stack is running:

   ```bash
   docker compose run --rm --no-deps ts3init python3 /ts3init.py --token
   ```

   `--no-deps` leaves the running services alone, so nothing is restarted.
2. In the TeamSpeak client, connected to the server, choose *Permissions → Use Privilege Key*
   (German client: *Rechte → Berechtigungsschlüssel benutzen*) and paste the key.

Your TeamSpeak identity joins the Server Admin group permanently and the key is used up. Generate
another key for each further admin or identity. An unused key gives admin rights to whoever has it.

| Show | Command |
|---|---|
| Unused privilege keys (printed in full) | `docker compose run --rm --no-deps ts3init python3 /ts3init.py --keys` |
| Members of the Server Admin group | `docker compose run --rm --no-deps ts3init python3 /ts3init.py --admins` |

#### Revoking admin keys and admin rights

Delete **all unused** Server Admin privilege keys:

```bash
docker compose run --rm --no-deps ts3init python3 /ts3init.py --revoke-keys
```

This doesn't affect people who have already used a key: they stay admin. To remove someone's admin
rights, right-click them in the TeamSpeak client and untick *Server Admin* under *Server Groups*
(German client: *Servergruppen*). List all current admins, including offline ones, with `--admins`
(see the table above).

`TS3_SERVERADMIN_PASSWORD` from `.env` is the password of the `serveradmin` ServerQuery account,
which `ts3init` and `tsapi` use. You don't type it into the TeamSpeak client.

`ts3init` recreates any missing channel of its built-in list on its next run. To delete one of those
for good, also remove it from `CHANNEL_NAMES` in `ts3init.py`.

---

## How channel switching works

When a pilot changes COM1 in the sim, JoinFS fires:

```
PUT http://tsapi:8081/usertochannel
{
  "comsupdate": [
    { "callsign": "AFR2222", "nickname": "Joe", "com1": "124.855", "com2": "122.800" }
  ]
}
```

`tsapi` handles this in a **single ServerQuery session** (`process_single_com_update` in
`tsquery_api/app.py`):

1. **`clientlist`** — find the TS3 client for this pilot. A client matches if its nickname
   equals the callsign exactly, or starts with `<callsign>_`. If no matching client is
   connected to TeamSpeak, nothing else happens (no channel is created or touched).
2. **`channellist -topic`** — find the channel whose **topic** (not name, not description)
   equals the frequency, case-insensitively and trimmed. **Matching is topic-only** — the
   channel's name is cosmetic and never read for matching purposes.
3. **`channelcreate`** — if no channel's topic matched, create one: `channel_name` and
   `channel_topic` are both set to the frequency string, and it's created **permanent**
   (`channel_flag_permanent=1`). It's created permanent first because `clientmove` needs a
   channel that won't immediately vanish.
4. **`clientmove`** — move the pilot's client into the channel.
5. **`channeledit channel_flag_permanent=0`** — *only if the channel was just created in
   step 3 above, and the move succeeded* — flip it to non-permanent so TeamSpeak's own
   built-in cleanup deletes it once it's empty.

### If you don't want automatic TS channel switching
Sometimes it happens that you want to chat on one fixed TS channel with your friends while having some AI ATC tools running and you need to change frequencies in the sim.
That's easily possible. 
To avoid unwanted automatic channel switching is to ensure the TS-Username doesn't match with the callsign reported from JoinFS. The same setup and callsign would not match if your TS-User doesn't match that criteria. To block that feature, just rename your TS-User (like adding a _ as first character or removing the callsign)

### The safety guarantee: manually created channels are never touched

Step 5 is gated by an in-memory "did I just create this channel in this request" flag —
there is no `channeldelete` call in the `/usertochannel` code path (the only deletion in this
codebase is the ATC route below, restricted to temporary channels named like a station callsign). If step 2 finds an
**already-existing** channel via its topic — including one a TeamSpeak admin created by
hand through the TeamSpeak client — that flag is never set, so steps 3 and 5 are skipped
entirely. The app moves the pilot into it and otherwise leaves it completely alone: no flag
changes, no deletion, ever.

This means a TS admin can pre-provision named channels for specific frequencies:

1. Create a channel normally in the TeamSpeak client (any name, e.g. "London Approach").
2. Set its **Topic** field to the exact frequency string (e.g. `124.85`).
3. Leave it as a normal permanent channel (the default) — do **not** mark it temporary/semi-permanent.

`tsapi` will find and use that channel via the topic match and will never delete or modify
it. Only channels the app creates on the fly (because no existing channel's topic matched)
are ever flagged temporary and auto-removed by TeamSpeak when they empty out.

### "Hub name" vs. "callsign" — two unrelated concepts

- **`JOINFS_HUB_NAME`** is purely a JoinFS concept: the public display name for this hub,
  shown in everyone's JoinFS hub list. It has nothing to do with TeamSpeak channels or topics.
- **Callsign** is the pilot/aircraft identifier JoinFS sends in the webhook payload, used only
  to find which TS3 client to move (the nickname-matching rule in step 1 above).


## ATC stations: temporary channels

An ATC station (EuroScope bridge or a future JoinFS ATC layer) reports itself like a COM update:

```
PUT http://tsapi:8081/atcstation        (publicly: https://<CADDY_DOMAIN>/atcstation)
{
  "comsupdate": [
    { "callsign": "EDDS_ATIS", "com1": "123.130", "text": "STUTTGART INFORMATION B ...", "online": true }
  ]
}
```

| Field | Required | Becomes |
|---|---|---|
| `callsign` | yes (`A-Z a-z 0-9 _`, 2-30 chars) | channel **name** |
| `com1` | when `online` (`118.800` format) | channel **topic** (so `/usertochannel` routes pilots in) |
| `text` | no (absent = keep, `""` = clear; max ~4000 bytes) | channel **description** |
| `online` | yes (boolean) | `true` = ensure channel, `false` = station left |

Per entry the response contains `action`: `created`, `updated`, `unchanged`, `deleted`, `delete_pending` or `noop`
(plus errors per entry). The route is idempotent.

- **Lifetime:** the channel is a TeamSpeak *temporary* channel with `channel_delete_delay` =
  `ATC_CHANNEL_STALE_TIMEOUT` seconds (`.env`, default `10800` = 3 h, max 65535). TeamSpeak removes it after it has
  been empty that long; every report of an online station refreshes the timeout.
- **`online: false`:** an empty channel is deleted at once. If users are inside, the timeout is set to 0, so the
  channel disappears as soon as the last user leaves. An unknown station is ignored (nothing is created).
- **Safety:** only a *temporary* channel whose name equals the reported callsign is ever modified or deleted;
  permanent or manually created channels are left alone. A temporary pilot-created frequency channel with the same
  topic is renamed to the callsign instead of being duplicated.
- **No authentication:** like `/usertochannel`, the route is open to anyone who can reach it. Restrict it at the
  network level if that matters to you.
- `ts3init.py` grants the required permission `i_channel_create_modify_with_temp_delete_delay`.

### ATIS agent (spoken ATIS in `*_ATIS` channels) — optional

The [teamspeak-atis-agent](https://github.com/joeherwig/teamspeak-atis-agent) reads the **description** of every channel
whose name ends in `_ATIS`, renders it with an offline TTS voice (a different English voice per station) and a bot
plays it in a loop in that channel; changing the description plays the new text. It is off by default — enable it with
the `atis` compose profile:

```bash
docker compose --profile atis up -d
```

- The bot is in a channel while a human is there **or** the channel has a normal delete delay; with `online:false`
  (delay 0) it leaves shortly after the last human so the channel can be removed. A channel containing the bot is
  never empty, so the stale timeout cannot remove it — set `ATIS_MAX_IDLE` if that matters.
- Neither container publishes a port, both run non-root with a read-only filesystem and no capabilities. They share
  the private network `atis` (172.28.200.0/24, agent `.10`, bot `.11`); the bot's web API has no token and only accepts
  the agent's fixed address, so there is no extra secret. Change the subnet only together with `ATIS_AGENT_IP` /
  `ATIS_BOT_URL` in `compose.yaml`, and make sure it does not collide with another Docker network on the host.
- The bot in each channel is named `<ICAO>-ATIS-bot` (e.g. `EDDS-ATIS-bot`), which never equals a callsign,
  so `/usertochannel` ignores it. The agent creates a server group "ATIS Bot" (join permissions only) for it.
- Audio files are deleted when the text changes, when the channel is deleted, and for channels that no longer exist
  (checked on every scan, including after a restart).
- On a server: copy `compose.yaml` and update `.env` as described in "Updating a running server via SSH", then
  `docker compose --profile atis up -d` (or add `--profile atis` to the systemd unit's command). The images
  `joeherwig/joinfs-atis-agent` and `joeherwig/joinfs-ts3audiobot` must be published at the pinned version first.

---

## Publishing images to Docker Hub

This applies to `tsapi` only — `joinfs-console`'s source and publishing live outside this repo.

### Manual (run once from your dev machine)

```bash
docker login
docker build -t $DOCKERHUB_USERNAME/joinfs-tsapi:latest ./tsquery_api && docker push $DOCKERHUB_USERNAME/joinfs-tsapi:latest
```

### Automated with GitHub Actions

Every push to `main` automatically builds and publishes the `tsapi` image.
See [.github/workflows/docker-publish.yml](.github/workflows/docker-publish.yml).

**One-time setup — add secrets in your GitHub repo:**

Go to **Settings → Secrets and variables → Actions → New repository secret**

| Secret | Value |
|---|---|
| `DOCKERHUB_USERNAME` | your Docker Hub username |
| `DOCKERHUB_TOKEN` | Docker Hub → Account Settings → Security → **New Access Token** |

After any push to `main`, GitHub builds the image. The server then only needs
`docker compose pull && docker compose up -d` (or `systemctl restart joinfs.service` on
Hetzner) — no build step on the server itself.

---

## Hetzner deployment (fresh server)

The easiest path is to create a Hetzner server with the **Docker CE** app, and paste the
contents of [hetzner-cloud-config.yaml](hetzner-cloud-config.yaml) into the **Cloud-init user
data** field — after editing the `CHANGE_ME_*` placeholders described at the top of that file.
This automatically:

- Writes `/opt/joinfs/.env`, `compose.yaml`, `ts3init.py`, and `query_ip_allowlist.txt`
- Detects the server's public IP and fills it into `JOINFS_HUB_DOMAIN`
- Installs and starts a `joinfs.service` systemd unit that pulls and (re)starts the stack on
  every boot, and can be used to update the stack at any time via
  `systemctl restart joinfs.service` (see [Updating a running server via SSH](#updating-a-running-server-via-ssh))

For a manual (non-cloud-init) setup, it's the same as local Setup above:

```bash
curl -fsSL https://get.docker.com | sh
git clone git@github.com:joeherwig/joinfs-teamspeak-docker-stack.git
cd joinfs-teamspeak-docker-stack
# create .env as above, including the TS3 password from first-boot logs
docker compose up --build -d
```

### Required firewall ports

| Port | Protocol | Service |
|---|---|---|
| 22 | TCP | SSH |
| 80 | TCP | Caddy — Let's Encrypt ACME challenge (redirects to 443) |
| 443 | TCP | Caddy — TLS for the JoinFS WebSocket (`/ws/`) and tsapi routes |
| 6112 | UDP | JoinFS hub |
| 9987 | UDP | TeamSpeak voice |
| 10011 | TCP | TeamSpeak ServerQuery |
| 30033 | TCP | TeamSpeak file transfer |

The JoinFS WebSocket (8765) and tsapi (8081) are intentionally **not** published on the
host — they're only reachable through Caddy on 443. See [TLS with Caddy](#tls-with-caddy).

---

## Updating a running server via SSH

This covers how to pick up changes from this repo — a new commit, a new `tsapi` image
published to Docker Hub, or an edit to one of the infra files — on a Hetzner server that's
already up and running.

### Step 1 — figure out what actually changed

The server was seeded once, at first boot, from `hetzner-cloud-config.yaml`. It does **not**
pull from this git repo on its own. So the update procedure depends on *which* files changed
between what's on the server and what's in this repo now:

| Changed | Lives on the server as | Needs manual copy? |
|---|---|---|
| `tsquery_api/` (tsapi source), or a new `joinfs-console` image tag | Docker image, pulled by `joinfs.service` | No — just restart the service (Step 3) |
| `compose.yaml` | `/opt/joinfs/compose.yaml` | Yes (Step 2) |
| `Caddyfile` | `/opt/joinfs/Caddyfile` | Yes (Step 2) |
| `ts3init.py` | `/opt/joinfs/ts3init.py` | Yes (Step 2) |
| `query_ip_allowlist.txt` | `/opt/joinfs/query_ip_allowlist.txt` | Yes (Step 2) |
| `hetzner-cloud-config.yaml` itself | only used at first boot (cloud-init) | No effect on a running server |

If you're not sure, `git diff` against the commit you last deployed and check whether any of
the four file paths above show up.

### Step 2 — copy infra file changes first (if any)

If `compose.yaml`, `Caddyfile`, `ts3init.py`, or `query_ip_allowlist.txt` changed, copy the
updated file(s) to `/opt/joinfs/` **before** restarting in Step 3, since `joinfs.service`
reads them from there, not from git:

```bash
scp compose.yaml Caddyfile ts3init.py query_ip_allowlist.txt root@<server-ip>:/opt/joinfs/
```

(`scp` any subset of those four — only send the ones that actually changed. If nothing in
the table above needs copying, skip straight to Step 3.)

### Step 3 — restart the stack (always required)

```bash
ssh root@<server-ip>
systemctl restart joinfs.service   # pulls latest images, recreates containers
journalctl -u joinfs.service -f    # optional: watch pull/start progress, Ctrl+C to stop following
```

This is safe to run at any time, whether or not infra files changed — it does **not** delete
the database, TeamSpeak channels/permissions, or JoinFS state, since those live in named
Docker volumes that persist across restarts. If nothing but application code changed, this
step alone is the full update.

### Step 4 — verify

```bash
ssh root@<server-ip>
docker compose -f /opt/joinfs/compose.yaml --env-file /opt/joinfs/.env ps
docker compose -f /opt/joinfs/compose.yaml --env-file /opt/joinfs/.env logs tsapi   # must NOT show "TS3 login failed"
docker compose -f /opt/joinfs/compose.yaml --env-file /opt/joinfs/.env logs caddy   # look for a successful certificate obtain/renew, no TLS errors
```

### Creating or updating `.env` on a running server

`.env` is never part of this repo (it's gitignored) and the Hetzner cloud-config only writes
`/opt/joinfs/.env` once, on first boot — so changing a value later (rotating a password,
fixing a `CHANGE_ME_*` placeholder, adding a newly-introduced variable like `CADDY_DOMAIN`)
means editing it directly on the server:

```bash
ssh root@<server-ip>
nano /opt/joinfs/.env        # edit values, then save (Ctrl+O, Enter, Ctrl+X in nano)
systemctl restart joinfs.service
```

To recreate it from scratch instead (e.g. it was deleted, or you want to start clean), copy
`.env.example` from your local clone of the repo up to the server, then fill it in:

```bash
scp .env.example root@<server-ip>:/opt/joinfs/.env
ssh root@<server-ip>
nano /opt/joinfs/.env         # fill in every value — none of the CHANGE_ME_*/blank
                              # placeholders work as-is
chmod 600 /opt/joinfs/.env
systemctl restart joinfs.service
```

Either way, verify afterwards with the same commands as [Step 4](#step-4--verify) above.

### Manually-managed server (no systemd unit)

If the server wasn't set up via `hetzner-cloud-config.yaml` (e.g. you cloned the repo
directly onto it, per [Setup](#setup)), updating is a normal `git pull`:

```bash
ssh root@<server-ip>
cd joinfs-teamspeak-docker-stack
git pull
docker compose pull && docker compose up -d
```

---

## TLS with Caddy

The `caddy` container terminates TLS on port 443 for everything external HTTPS/WSS clients need:

- `https://<CADDY_DOMAIN>/ws/` — proxies, with the path unchanged, to the JoinFS
  WebSocket feed on `joinfs:8765`. JoinFS only serves URLs under `/ws/`, so the prefix must not be stripped.
- `https://<CADDY_DOMAIN>/usertochannel`, `/atcstation`, `/users`, `/channels`, `/channel`, `/move` — proxy
  as-is to `tsapi:8081`.

Routing is defined in [Caddyfile](Caddyfile), read via a bind-mounted volume. The only
configuration needed is `CADDY_DOMAIN` in `.env` — Caddy requests and renews a Let's Encrypt
certificate for that domain automatically the first time it starts, which requires:

- A DNS A/AAAA record for `CADDY_DOMAIN` already pointing at this server's public IP
- Ports 80 and 443 reachable from the internet (80 is used for the ACME HTTP challenge, then
  Caddy redirects HTTP → HTTPS)

Certificates and Caddy's internal state persist in the `caddy_data`/`caddy_config` named
volumes, so renewals survive container restarts. `tsapi` (8081) and the JoinFS WebSocket
(8765) are not published on the host directly — only Caddy is, on 80/443.

If you change [Caddyfile](Caddyfile) itself, see
[Updating a running server via SSH](#updating-a-running-server-via-ssh) for how to get it
onto an already-deployed server.

## API endpoints (tsapi)

Reachable through Caddy at `https://<CADDY_DOMAIN>/<path>` (see [TLS with Caddy](#tls-with-caddy)).

| Method | Path | Description |
|---|---|---|
| `PUT` | **`/usertochannel`** | Move pilot to COM frequency channel (called by JoinFS webhook) |
| `PUT` | **`/atcstation`** | Create/update/remove the temporary channel of an ATC station (see [ATC stations](#atc-stations-temporary-channels)) |
| `GET` | `/users` | List connected TS3 clients |
| `GET` | `/channels` | List TS3 channels |
| `PUT` | `/channel` | Create a channel manually |
| `PUT` | `/move` | Move a client by clid/cid |

---

## Contributing

Issues and pull requests are welcome.

- For bugs or feature requests, open a GitHub issue describing what you expected vs. what
  happened (include relevant `docker compose logs` output where applicable).
- For pull requests: fork the repo, branch off `main`, and keep changes focused — a PR that
  fixes one thing is much easier to review than one that bundles unrelated cleanup.
- This repo only contains `tsquery_api/` (Flask) and the Docker Compose / Caddy / cloud-init
  glue around it — `joinfs-console`'s source lives elsewhere, so JoinFS-specific bugs
  (hub behavior, WebSocket payload format, etc.) aren't fixable here.
- If you change `compose.yaml`, `Caddyfile`, `ts3init.py`, or `query_ip_allowlist.txt`, please
  also update the matching copy embedded in `hetzner-cloud-config.yaml` (see
  [Updating a running server via SSH](#updating-a-running-server-via-ssh)) so the two don't
  drift apart.
- By submitting a contribution, you agree it's licensed under the same terms as the rest of
  this repo (see [License](#license)).

---

## License

This project is licensed under
[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) (Attribution-NonCommercial-ShareAlike) —
see [LICENSE](LICENSE) for the full terms.

In short: you're free to use, share, and adapt this stack for your own flight-sim community,
as long as you give attribution, don't use it (or a derivative of it) for a commercial
purpose, and share any adaptations under the same license.
