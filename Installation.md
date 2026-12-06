# Installation

🇬🇧 **English** · 🇹🇷 [[Türkçe|Kurulum]]

The central server is installed with Docker Compose. The Compose file runs the application together with a
PostgreSQL 17 database.

## Requirements

- A Linux server with Docker Engine 24+ and Docker Compose v2.24+, and `git`.
- Internet access for the first build. HTTPS access to `api.osv.dev` and `www.cisa.gov` for the security data. For
  networks without internet access see [section 8 of the installation guide](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/installation.md#8-networks-without-internet-access).
- Recommended resources: 1 core, 1 GB memory and 5 GB disk for up to 100 servers.

Without Docker, install it with the official script: `curl -fsSL https://get.docker.com | sudo sh`

## Steps

```sh
git clone https://github.com/alptekinsunnetci/netio.patchman.git
cd netio.patchman
cp .env.example .env       # optional: PATCHMAN_BASE_URL=https://patchman.your-domain
docker compose up -d --build
docker compose ps          # the STATUS column should show "healthy"
```

1. Open `http://<server-address>:8080` in a browser. As the database is empty, the **Initial Setup** page opens; create
   the administrator account.
2. On **Settings → Server configuration**, enter the external address the agents will use as **Server address** (e.g.
   `https://patchman.your-domain`). The agent install command uses this address.
3. For e-mail notifications, define the SMTP server on the same page and send a test e-mail.

Next step: [[Agent Installation|Agent-Installation]].

## HTTPS and reverse proxy

Agents and browsers should connect to the server over HTTPS. The recommended way is a reverse proxy such as nginx,
Caddy or HAProxy. With a reverse proxy, turn on **Trust the X-Forwarded-For and X-Forwarded-Proto headers of a reverse
proxy** in the dashboard (`PATCHMAN_TRUST_PROXY=true`).

nginx example:

```nginx
location / {
    proxy_pass http://127.0.0.1:8080;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    client_max_body_size 64m;
}
```

- If the reverse proxy runs on the same machine, put `PATCHMAN_PUBLISH_PORT=127.0.0.1:8080` into `.env`, so the
  dashboard is not reachable unencrypted from outside.
- Plesk, Caddy and letting the server terminate TLS itself: [section 3 of the installation guide](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/installation.md#3-tls-and-reverse-proxy).

## Database

| Option | Setting |
|---|---|
| PostgreSQL from Compose (default) | Nothing to set; the password is generated on first start |
| SQLite | `.env`: `PATCHMAN_DATABASE_URL=sqlite` |
| External PostgreSQL | `.env`: `PATCHMAN_DATABASE_URL=postgres://user:password@host:5432/database?sslmode=require` |

An older SQLite installation is copied to an empty PostgreSQL database automatically on first start.

## Configuration

Most settings are made in the dashboard and need no restart. The `PATCHMAN_*` variables in `.env` only give the
initial values. All options are described in [.env.example](https://github.com/alptekinsunnetci/netio.patchman/blob/main/.env.example).

| Variable | Description |
|---|---|
| `PATCHMAN_BASE_URL` | External address used by the dashboard and the agents |
| `PATCHMAN_PUBLISH_PORT` | Port Docker publishes (`127.0.0.1:8899` binds to the local interface only) |
| `PATCHMAN_TIMEZONE` | Time zone for display and schedules (default `Europe/Istanbul`) |
| `PATCHMAN_LOCALE` | Default language: `tr-TR`, `en-US`, `de-DE`, `ru-RU` |
| `PATCHMAN_DATABASE_URL` | PostgreSQL address or `sqlite` |
| `PATCHMAN_OSV_URL`, `PATCHMAN_KEV_URL`, `PATCHMAN_EPSS_URL`, `PATCHMAN_MSRC_URL`, `PATCHMAN_EOL_URL` | Data sources; `off` turns one off |
| `PATCHMAN_OFFLINE` | Offline mode: match only against data imported from `/data/offline` (see below) |
| `PATCHMAN_SMTP_*` | E-mail server |

## Offline (air-gapped) mode

Without internet access, turn on **Offline mode** under **Settings → Server configuration** (or `PATCHMAN_OFFLINE=true`).
The server then sends no requests to OSV, CISA KEV, EPSS, Microsoft or endoflife.date and matches against imported data:

```sh
# on a machine with internet access (same version):
netio-patchman-server offline-download -out ./offline -ecosystems "Debian,Ubuntu,npm"
# on the server (Docker Compose):
docker compose cp ./offline/. server:/data/offline
```

The panel shows the download command with the ecosystems your installation uses, the imported files and an
**Import now** button. Refresh the data regularly (for example weekly). Details:
[installation guide, section 8.1](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/installation.md#81-offline-mode).
