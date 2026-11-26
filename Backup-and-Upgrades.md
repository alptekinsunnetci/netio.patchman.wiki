# Backup and Upgrades

🇬🇧 **English** · 🇹🇷 [[Türkçe|Yedekleme-ve-Surum-Yukseltme]]

## Upgrading to a new release

```sh
cd netio.patchman
git pull
docker compose up -d --build
```

- The database schema is updated automatically on start; take a backup first.
- With automatic updates on, agents move to the new version on their own. With signed agent updates, sign the new
  release and copy it to `/data/agent` first ([Agent Installation](Agent-Installation#signed-agent-updates)).
- When a new release is published, administrators see a notice in the dashboard (optionally by e-mail).

### Updating from the dashboard (optional)

```sh
echo "COMPOSE_PROFILES=updater" >> .env
docker compose up -d --build
```

Then **Settings → Server configuration → Product version → Update now**: the updater runs `git pull --ff-only`, a
backup, the build, the restart and a health check. The panel shows the steps, the elapsed time and the output live,
and administrators see the current step on every other page too. The panel is out of reach for a short time while the
server restarts; the page reloads by itself when the work is done and shows the result. The updater has access to the Docker socket, so turn it on only if
you need it.

## Backups

**Automatic backups** are on by default: every day at 02:30 to `/data/backups/`, the newest 7 are kept. The settings
and the **Back up now** button are under **Settings → General → Automatic backup**. Backups are SQLite files whichever
database is used.

Manual backup:

```sh
docker compose exec server netio-patchman-server backup -out /data/backup.db
docker compose cp server:/data/backup.db ./backup-$(date +%Y%m%d).db
```

Restore:

```sh
docker compose stop server
docker compose run --rm --no-deps server restore -in /data/backups/<file>.db
docker compose start server
```

Backups contain the SMTP password too; protect them accordingly and copy them off the server regularly.

## Administrator password and two-factor authentication

```sh
docker compose exec server netio-patchman-server reset-password -email admin@your-domain
docker compose exec server netio-patchman-server reset-mfa -email admin@your-domain
```
