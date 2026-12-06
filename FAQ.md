# Frequently Asked Questions

🇬🇧 **English** · 🇹🇷 [[Türkçe|SSS]]

**Do I need to open a port on the managed servers?**
No. The agent connects to the central server itself; it only needs HTTPS access to the central server.

**How many servers can it manage?**
It is designed for hundreds of servers. For up to 100 servers, 1 core, 1 GB memory and 5 GB disk are recommended.

**Are updates installed automatically?**
No. Updates are installed only when started from the dashboard, by a scheduled rule or through the API. Scheduled
updates do not reboot the server unless that option is chosen explicitly.

**Does it work without internet access?**
Yes. Agents can be installed offline, and in offline mode (1.3.0 or later) the server matches vulnerabilities
against OSV archives, the KEV catalog and EPSS data downloaded on another machine and copied over; the data sources can
also point to internal mirrors. The dashboard uses no external resources (CDNs, fonts). See section 8 of the
[installation guide](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/installation.md#8-networks-without-internet-access).

**Are Windows servers supported?**
Yes: Windows Server 2016-2025 and Windows 10/11. Windows Update updates, the CVEs the KBs fix, installed programs,
winget updates and resource monitoring are supported.

**Where does the vulnerability data come from?**
OSV.dev (the distributions' official security advisories and CVE records), CISA KEV, FIRST EPSS and the Microsoft
Security Update Guide. Descriptions are shown as published by their source, without translation.

**Which database is used?**
PostgreSQL 17 from Compose by default. SQLite or an external PostgreSQL can be used instead.

**Which languages does the interface support?**
English, German, Russian and Turkish. Every user chooses their own language.

**Can users sign in with Active Directory or single sign-on?**
Yes: OpenID Connect (Keycloak, Microsoft Entra ID, Okta, Authentik…) and LDAP/Active Directory, set up under
**Settings → Sign-in**. Directory groups can set the role and the visible server groups. Local accounts keep working.

**What is the license?**
Apache License 2.0 + Commons Clause: you may use, change and distribute it, but you may not sell the software or a
service based on it. Details are in the LICENSE file of the repository.
