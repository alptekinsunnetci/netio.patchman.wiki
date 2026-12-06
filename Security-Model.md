# Security Model

🇬🇧 **English** · 🇹🇷 [[Türkçe|Guvenlik-Modeli]]

This page is a short summary. Components, data flows, trust boundaries, the threat model and a hardening checklist:
**[Architecture and security model](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/architecture-and-security.md)** · [Türkçe](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/mimari-ve-guvenlik.md)

## Agent

- The agent opens no port; it connects to the central server over HTTPS.
- Jobs run fixed package manager commands without a shell; package names are validated on the server and on the agent.
- The dashboard cannot send a command line to the agent. Custom checks are only root-owned scripts the server's
  administrator put into the `health.d` folder.
- With `PATCHMAN_REMOTE_UPDATES=false` a server only sends its inventory and runs no jobs.
- When the agent updates itself, it checks the SHA-256 hash of the downloaded file and keeps the previous version.
- With [signed agent updates](Agent-Installation#signed-agent-updates) agents install only releases signed with a key
  kept away from the server, so even a compromised server cannot hand them a binary of its own.

## Server

- Session tokens, enrollment tokens, agent secrets and API keys are stored only as SHA-256 hashes.
- Every form submission passes a CSRF token and an Origin/Referer check; the Content Security Policy (CSP) blocks inline
  scripts.
- Roles: **Administrator** > **Operator** > **Viewer**. Operators and viewers can be limited to certain groups.
- Two-factor authentication with an authenticator app (TOTP) or passkeys (WebAuthn: phone, FIDO2 security key,
  fingerprint or face unlock) and one-time recovery codes; an administrator can make it mandatory for all users.
- Single sign-on: OpenID Connect authorization code flow with PKCE, state and nonce; the ID token's signature, issuer,
  audience and expiry are checked. LDAP/Active Directory only over LDAPS or StartTLS (except on the local machine).
  Directory groups can set roles and server groups; a local administrator account always works, and
  `reset-password` turns any account back into a local one. A local account is never taken over by a provider sign-in.
- Failed sign-ins and wrong API keys are rate-limited per IP.
- Critical actions are written to the audit log with user and IP address.

## Data

- The database password is generated randomly at the first installation and no port is published for it.
- Secrets (SMTP password, channel tokens) are never shown in full in the dashboard and are removed from error messages.
- Outbound connections go only to the security data sources (OSV.dev, CISA, FIRST, Microsoft, endoflife.date) and the
  optional version check; all of them can be turned off.

## Reporting a vulnerability

If you found a vulnerability, do not open a public issue; report it privately through GitHub:
[Report a vulnerability](https://github.com/alptekinsunnetci/netio.patchman/security/advisories/new). Supported
versions, scope and process: [security policy](https://github.com/alptekinsunnetci/netio.patchman/blob/main/SECURITY.md).
