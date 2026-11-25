# Notifications and Integrations

🇬🇧 **English** · 🇹🇷 [[Türkçe|Bildirimler-ve-Entegrasyonlar]]

## Notification center and e-mail

**Notifications** shows new vulnerabilities, agent connection state, job results, overdue findings, ends of support,
resource warnings and system events. E-mail notifications are set under **Settings → General → Email notifications**
(minimum severity, digest threshold, recipients). The SMTP server is on the **Server configuration** page.

## Notification channels

Added on **Settings → Notification channels**:

| Channel | What you need |
|---|---|
| Slack | An Incoming Webhook address |
| Microsoft Teams | A webhook address created with Workflows (Adaptive Card) |
| Telegram | Bot token and chat id |
| Webhook (JSON) | The address of your system; optional HMAC-SHA256 signature |
| Jira | Address, user, API token, project key |
| ServiceNow | Instance address, user, password, table (default `incident`) |
| GLPI | REST API address, user token, App-Token |
| Zabbix (trapper) | Zabbix server, host name, item key |

Every channel subscribes to a minimum level (info, warning, critical) or to chosen **events**: critical CVE, KEV, EOL,
update started/succeeded/failed, rollback, reboot required, health and resource warnings, SLA, score, server offline,
standard deviation, rolling update, software change. Failed deliveries are retried after 5 s, 30 s and 2 min; the
channel page keeps the **Delivery history**, and a failed delivery can be sent again.

### Webhook signature

With a signing secret:

- `X-Netio-Patchman-Signature: sha256=<hex>`: HMAC-SHA256 of the body
- `X-Netio-Patchman-Signature-V2: t=<time>,sha256=<hex>`: signature of `<time>.<body>`; the receiver can reject old requests

Verification example and body fields: [docs/api.en.md](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/api.en.md#webhooks-and-ticketing-systems).

## Grafana, Prometheus, Netdata, Zabbix

- **Prometheus:** `/metrics` is read with an API key. See [[REST API and Prometheus|REST-API-and-Prometheus]].
- **Grafana:** dashboards are built from the Prometheus data.
- **Netdata:** the `go.d/prometheus` collector reads the same address.
- **Zabbix:** the Zabbix channel for events, an HTTP agent item for state metrics.
