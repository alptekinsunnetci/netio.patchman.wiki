# Vulnerabilities

🇬🇧 **English** · 🇹🇷 [[Türkçe|Guvenlik-Aciklari]]

## How are they detected?

- **Linux:** Installed package versions are matched with the distributions' official security data through
  [OSV.dev](https://osv.dev). Debian, Ubuntu and Alpine use the source package, RPM distributions the binary package
  version with its epoch.
- **Windows:** The CVEs every pending KB fixes come from the Microsoft Security Update Guide; on servers that are behind,
  the older updates the KB supersedes are taken into account.
- **Prioritization:** Vulnerabilities in the CISA Known Exploited Vulnerabilities (KEV) catalog are marked; the FIRST
  EPSS score (probability of exploitation within 30 days) is shown for each vulnerability.
- Vulnerability titles, descriptions and CVSS scores are shown as published by their source; they are not translated.

![Vulnerabilities](https://raw.githubusercontent.com/alptekinsunnetci/netio.patchman/main/docs/images/vulnerabilities.png)

## Severity

Order: CVSS v3 computed from the official CVE record → the distribution's CVSS v3 score → the distribution's qualitative
rating (Ubuntu priority, Debian urgency, Red Hat) → CVSS v2 → unknown.

## Resolution statuses

| Status | Meaning |
|---|---|
| Open | Not handled yet |
| In Progress | Being worked on |
| Risk Accepted | Accepted for a period (30/90/180/365 days); when it ends the finding opens again |
| False Positive | Does not affect the server |
| Resolved | Set automatically when the package is updated |

## Risk acceptance rules

Recurring decisions are made once on the **Risk acceptance rules** page: a rule names CVEs and/or packages (globs such
as `CVE-2024-*` or `linux-*`), optionally a server group and a highest severity, the status (Risk Accepted or False
Positive), a reason and a term. It applies to every open finding without a manual decision, including findings found
later. Actively exploited (KEV) vulnerabilities are left out unless the rule includes them. A paused rule takes no
new findings; deleting a rule reopens the findings it decided. Every change is audited.

## Remediation times (SLA)

Days per severity (default critical 15, high 30, medium 90, low 180). Overdue findings are marked, shown on the
dashboard and in reports, and notified.

## Security score

A score of 0-100 for every server, group and the fleet (higher is better). Deductions: open CVEs (by severity, KEV, EPSS
and SLA; a CVE counts once, with its highest criterion), operating systems and software out of support, security
updates not tied to a vulnerability. The weights are changed on **Settings → Security score weights**.

## Compliance and audit reports

Reports for audits are produced in the **Compliance & Audit** area: one or more assessment frameworks, a shared evidence
repository protected by a hash chain, versions, manual reviews and PDF / CSV / JSON exports. Reports rely on technical
evidence; they are not a certification or a statement of conformity. Details: [[Compliance and Audit|Compliance-and-Audit]].
