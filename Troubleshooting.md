# Troubleshooting

🇬🇧 **English** · 🇹🇷 [[Türkçe|Sorun-Giderme]]

## The server does not appear in the list

1. Check that the agent service runs: `systemctl status netio-patchman-agent` (Windows: `Get-Service netio-patchman-agent`).
2. Look at the logs: `journalctl -u netio-patchman-agent -n 50` (Windows: `C:\ProgramData\netio-patchman\agent.log`).
3. Try to reach the central address from the server: `curl -I https://patchman.your-domain/login`.
4. The enrollment token may have expired or reached its use limit; create a new token and repeat the installation.
5. With an internal certificate authority, set the agent's CA file (see section 3.3 of the
   [installation guide](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/installation.md#33-internal-certificate-authority)).

## Resource usage keeps waiting for the first measurement

- The agent version must be 1.0.2 or later (shown on the Agents page). 1.0.1 agents send no samples.
- Check that the interval under **Settings → General → Resource monitoring** is not 0.
- The first sample arrives within a few minutes after the agent's first connection.

## No vulnerabilities found, or a scan error

- Check the last scan time and the error under **Settings → General → Scan status**.
- The central server needs HTTPS access to `api.osv.dev`.
- The first scan downloads the KEV and EPSS data and can take a few minutes.
- On unsupported distributions the inventory and updates are still shown; no vulnerability matching is done.

## An update job is "partially succeeded" or "failed"

Read the command output on the job page. Common causes: held packages, dependency conflicts, repository errors, a full
disk. After fixing the cause, use **Retry remaining**.

## The dashboard cannot be reached

```sh
docker compose ps
docker compose logs --tail 100 server
```

If the database transfer or the schema update fails, the server does not start; the error is in the log.

## Lost password or phone

```sh
docker compose exec server netio-patchman-server reset-password -email admin@your-domain
docker compose exec server netio-patchman-server reset-mfa -email admin@your-domain
```
