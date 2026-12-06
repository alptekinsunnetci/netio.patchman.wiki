# netio.patchman

🇬🇧 **English** · 🇹🇷 [[Türkçe|Ana-Sayfa]] · [Live demo](https://alptekinsunnetci.github.io/netio.patchman/demo/en/dashboard.html)

**Central security, update and monitoring management for Linux and Windows servers**

netio.patchman is a self-hosted platform that manages the vulnerabilities, pending updates, software inventory and
resource usage of hundreds of Linux and Windows servers from one dashboard. The interface is available in English,
German, Russian and Turkish. Every page of this wiki exists in English and Turkish; the flags at the top of each page
switch the language.

![Dashboard](https://raw.githubusercontent.com/alptekinsunnetci/netio.patchman/main/docs/images/dashboard.png)

> [!WARNING]
> The software is provided as is. All risk from using it lies with the user; try updates on test servers first and
> take regular backups. Details are in the [Disclaimer](https://github.com/alptekinsunnetci/netio.patchman#disclaimer)
> section of the README.

## What it does

- **Vulnerability scanning:** Installed package versions are matched with the distributions' security data on OSV.dev,
  Windows updates with the Microsoft Security Update Guide. CISA KEV and FIRST EPSS set the priorities.
- **Central updates:** Security updates, all updates or selected packages on one server, on selected servers or on the
  whole fleet. Preview (dry-run), scheduled maintenance windows, rolling (canary) updates and rollback without snapshots.
- **Resource monitoring:** CPU, memory, swap and disk usage; 30-day charts and automatic warning limits.
- **Software inventory:** 399 server products are recognized; end-of-life (EOL) tracking, server standards and a
  deviation report.
- **Compliance & audit:** One reporting engine, a shared evidence repository, four assessment frameworks, versions and
  PDF / CSV / JSON exports ([[Compliance and Audit|Compliance-and-Audit]]).
- **Containers, applications and SBOM:** The images of running Docker, Podman and Kubernetes (containerd, CRI-O)
  containers and the libraries applications bring with them (npm, PyPI, Composer, Maven, Go, RubyGems, crates.io,
  NuGet) are scanned for vulnerabilities; a server's packages are exported as CycloneDX or SPDX
  ([[Inventory and Software|Inventory-and-Software]]).
- **Offline (air-gapped) mode:** Vulnerability data is downloaded once on a machine with internet access and imported
  by the server ([[Installation|Installation]]).
- **Sign-in:** Local accounts, single sign-on (OpenID Connect) and LDAP/Active Directory with group mappings;
  two-step verification with an authenticator app or passkeys ([[Security Model|Security-Model]]).
- **Security scores, notification channels** (Slack, Teams, Telegram, webhook, Jira, ServiceNow, GLPI, Zabbix, syslog/SIEM),
  weekly or monthly **management summaries** with a PDF report, a
  **REST API** and **Prometheus** metrics.

## How it works

```
Agent ──(HTTPS, the agent connects)──▶ Central server ──▶ OSV.dev / CISA KEV / EPSS / MSRC
  ▲                                        │
  └──────────── jobs, settings ◀───────────┘          Browser ──▶ Dashboard
```

The agent opens no port on the managed server. It connects to the central server at regular intervals, sends its
inventory and picks up pending jobs. The central server runs with Docker Compose on PostgreSQL (or SQLite).

## Getting started

1. [[Installation]]: install the central server with Docker Compose.
2. [[Agent Installation|Agent-Installation]]: install the agent on Linux and Windows servers.
3. [[Vulnerabilities]] and [[Update Management|Update-Management]]: prioritize the vulnerabilities and apply updates.

## Supported systems

| System | Inventory and updates | Vulnerability scanning |
|---|---|---|
| Debian, Ubuntu and derivatives (Mint, Pop!_OS, Raspberry Pi OS etc.) | apt | ✓ |
| AlmaLinux, Rocky Linux, Red Hat Enterprise Linux, Oracle Linux, CloudLinux | dnf / yum | ✓ |
| CentOS 7, CloudLinux 7, Oracle Linux 7 | yum | ✓ (with Red Hat 7 and TuxCare ELS data) |
| SUSE Linux Enterprise, openSUSE Leap | zypper | ✓ |
| Alpine Linux | apk | ✓ |
| CentOS Stream, Amazon Linux, Fedora and others | ✓ | — |
| Windows Server 2016-2025, Windows 10 and 11 (x64) | Windows Update | ✓ |

The full list and the distribution mappings are in the **Supported systems** section of the
[README](https://github.com/alptekinsunnetci/netio.patchman#readme).

## Documentation

| Document | Contents |
|---|---|
| [README](https://github.com/alptekinsunnetci/netio.patchman#readme) · [Türkçe](https://github.com/alptekinsunnetci/netio.patchman/blob/main/README.tr.md) | Features, quick installation, configuration |
| [Architecture and security model](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/architecture-and-security.md) · [Türkçe](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/mimari-ve-guvenlik.md) | Architecture, trust boundaries, threat model, hardening checklist |
| [Installation and operations guide](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/installation.md) · [Türkçe](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/kurulum.md) | Production setup, agents, backups, upgrades |
| [User guide](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/usage.md) · [Türkçe](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/kullanim.md) · [Deutsch](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/usage.de.md) · [Русский](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/usage.ru.md) | Every page of the dashboard |
| [REST API and Prometheus](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/api.en.md) · [Türkçe](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/api.md) | REST API, Prometheus, integrations |

## Contributing and contact

- **Live demo:** try the dashboard with sample data, nothing to install: [English](https://alptekinsunnetci.github.io/netio.patchman/demo/en/dashboard.html) · [Türkçe](https://alptekinsunnetci.github.io/netio.patchman/demo/tr/dashboard.html).
- **Contributing:** [contributor guide](https://github.com/alptekinsunnetci/netio.patchman/blob/main/CONTRIBUTING.md) (development environment, tests, CI, rules) · [good first issues](https://github.com/alptekinsunnetci/netio.patchman/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) · [feature request](https://github.com/alptekinsunnetci/netio.patchman/issues/new?template=feature_request.yml).
- **Reporting a vulnerability:** report it privately, not in a public issue: [security policy](https://github.com/alptekinsunnetci/netio.patchman/blob/main/SECURITY.md).
- [Code of conduct](https://github.com/alptekinsunnetci/netio.patchman/blob/main/CODE_OF_CONDUCT.md) · [Releases](https://github.com/alptekinsunnetci/netio.patchman/releases)
