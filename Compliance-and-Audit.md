# Compliance and Audit

🇬🇧 **English** · 🇹🇷 [[Türkçe|Uyum-ve-Denetim]]

The reports organizations need for audits come from one place: the **Compliance & Audit** group in the sidebar. There
are no separate menus or report systems per framework: one reporting engine, one shared evidence repository and a
separate control assessment for every framework.

> [!NOTE]
> Reports are based on technical evidence that is collected automatically; they are not a certification or a statement
> of conformity. The assessment and the decision belong to the auditor. This note appears in every report and every
> export.

| Section | Contents |
|---|---|
| **Overview** | Recent reports and their control outcomes, size of the evidence repository, the date evidence collection began |
| **Compliance Reports** | Creating reports, versions, reviews, finalizing, PDF / CSV / JSON export |
| **Audit Evidence** | The shared evidence repository: search, details, hashes, the controls an item supports; adding manual evidence |
| **Audit History** | Report versions, the user audit log (administrators), the integrity check of the evidence chain |
| **Compliance Policies** | Enabled frameworks, thresholds of the automated checks, control applicability, server standards |

## Assessment frameworks

Control ids and descriptions are netio.patchman's own wording; no standard's text is copied.

| Framework | Scope | Controls |
|---|---|---|
| Information security management audits (`isms`) | Asset inventory, vulnerability management, configuration, change, logging, monitoring, backup, access, lifecycle, risk, policies | 12 |
| IT baseline protection audits (`baseline`) | Patch and change management; separate controls for Linux servers, Windows servers and Windows clients | 12 |
| IT service management assessments (`itsm`) | Change enablement, release and deployment, configuration and asset management, monitoring, service levels | 8 |
| General security & patch compliance (`general`) | Basic security and update controls with measurable targets | 12 |

When several frameworks are chosen, evidence and checks are computed once, every framework is assessed separately with
its own controls and the result is a single report. For example, a successfully installed Windows security update is
one evidence item; in the same report it appears in the matching controls of all four frameworks (vulnerability
management, patch management, change, update success), each time with its own relevance (primary or supporting).

## The evidence repository

Evidence is collected every minute from existing records while the server runs: update and change jobs, resolved
vulnerabilities, the audit log, standard deviations, backups, the daily inventory and manual evidence added by users
(title, date and location of policy and process documents). The daily state of every server is stored as well, so a
12-month audit period can be reported even after jobs and resolved findings were removed by the retention period.

- Items never change. The SHA-256 hash of every item covers its content and the hash of the item before it (a hash
  chain); if an item is changed or removed, **Audit History → Evidence integrity** shows it.
- Evidence retention is independent of operational data (default 1095 days, at least 400). Evidence used by final report
  versions is never removed.
- On the first run, older records that still exist are taken over too and marked **Retroactive**.

## Reports, versions and exports

**Compliance Reports → New report**: choose a title, frameworks, the audit period (last 30/90 days, last quarter, last
12 months, last calendar year or a custom range of up to 731 days), the scope (all servers or a group) and optionally
platforms.

- Every generation opens a new **version**; earlier versions stay unchanged. On a large fleet, a version that is not
  ready within a few seconds is finished in the background and shown as **Generating…** in the list.
- Administrators record a **manual review** for every control; it is stored next to the automated outcome and does not
  change it.
- **Finalize version** freezes the version and its reviews; a final version is protected by a separate SHA-256.
- Exports are built from the stored version: **PDF** (generated on the server, version hash in the page footer),
  **CSV** (a ZIP with summary, controls, checks, gaps, assets, evidence) and **JSON** (all evidence with hashes).

## Permissions

All roles see and export reports and evidence. Creating reports and new versions and adding manual evidence is open to
operators and administrators; reviews, finalizing, deleting and policy changes to administrators. Users with group-based
access only create reports for one of their groups and only see the evidence of their own servers.

Details: [User guide, Compliance & Audit](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/usage.md#compliance--audit) ·
[Türkçe](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/kullanim.md#uyum-ve-denetim) ·
API: `/api/v1/compliance/...` ([[REST API and Prometheus|REST-API-and-Prometheus]])
