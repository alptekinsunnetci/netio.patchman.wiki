# netio.patchman in English

🇬🇧 **English** · 🇹🇷 [[Türkçe|Home]]

The wiki pages are written in Turkish. Everything below is available in English in the repository; the panel itself
can be used in English, German, Russian and Turkish (**My Profile → Interface language**).

**netio.patchman** is a self-hosted platform for centralized Linux and Windows vulnerability and update management
across hundreds of servers: vulnerability scanning (OSV.dev, CISA KEV, EPSS, Microsoft Security Update Guide), central
updates with preview, schedules and rolling (canary) updates, rollback, software inventory with end-of-life tracking,
resource monitoring, security scores, compliance and audit reports, notification channels, a REST API and Prometheus
metrics. The agent opens no ports; it connects to the server over HTTPS.

> [!WARNING]
> The software is provided as is. All risk from using it lies with the user; try updates on test servers first and
> take regular backups. See the [disclaimer](https://github.com/alptekinsunnetci/netio.patchman#disclaimer).

## Documentation

| Document | Contents |
|---|---|
| [README](https://github.com/alptekinsunnetci/netio.patchman#readme) | Features, quick installation with Docker Compose, configuration, supported systems |
| [Installation and operations guide](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/installation.md) | Production setup, TLS and reverse proxy, agent rollout (Linux and Windows), backups, upgrades, offline networks, troubleshooting |
| [User guide](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/usage.md) | Every page of the panel: servers, vulnerabilities, updates, schedules, rollouts, compliance & audit, notifications |
| [REST API and Prometheus](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/api.en.md) | API keys, endpoints, fields, webhooks, metrics, Grafana/Netdata examples |
| [Architecture and security model](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/architecture-and-security.md) | Components, data flows, trust boundaries, threat model, hardening checklist |

## Try it and take part

- [Live demo](https://alptekinsunnetci.github.io/netio.patchman/demo/en/dashboard.html): click through the panel with sample data, nothing to install.
- [Contributing](https://github.com/alptekinsunnetci/netio.patchman/blob/main/CONTRIBUTING.md): development environment, tests, CI, rules; issues and pull requests can be written in English.
- [Good first issues](https://github.com/alptekinsunnetci/netio.patchman/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) · [Feature request](https://github.com/alptekinsunnetci/netio.patchman/issues/new?template=feature_request.yml)
- Found a vulnerability? Report it privately: [security policy](https://github.com/alptekinsunnetci/netio.patchman/blob/main/SECURITY.md).
- [Code of conduct](https://github.com/alptekinsunnetci/netio.patchman/blob/main/CODE_OF_CONDUCT.md) · [Releases](https://github.com/alptekinsunnetci/netio.patchman/releases)
