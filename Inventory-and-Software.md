# Inventory and Software

🇬🇧 **English** · 🇹🇷 [[Türkçe|Envanter-ve-Yazilimlar]]

## Server inventory

The **Server Inventory** page shows every server's operating system, state, resource usage, security score,
vulnerability counts and pending updates. The list can be filtered by state, operating system, platform
(virtual/physical), group and score, and downloaded as CSV. Bulk updates can be started on selected servers.

![Server inventory](https://raw.githubusercontent.com/alptekinsunnetci/netio.patchman/main/docs/images/servers.png)

Tabs of the server page: **Vulnerabilities**, **Pending Updates**, **Installed Packages**, **Watched**, **Software**,
**Containers**, **Applications**, **Health**, **Job History**, **System Information**.

## Containers

On Linux servers running Docker or Podman, the agent (1.2.0 or later) reads the operating system and the package
database (dpkg, also distroless; apk; rpm) of every running container's image and the server scans them like a host.
The **Containers** tab groups containers by image with the image's vulnerabilities. The agent runs nothing inside
containers and never follows a symbolic link out of one. Container findings are kept apart: they do not count in the
security score, SLAs, notifications or compliance reports; they are fixed by rebuilding the image. Turn it off with
`PATCHMAN_CONTAINERS=false` in `agent.env`.

On Kubernetes nodes with containerd or CRI-O, the agent (1.3.0 or later) finds the pod containers with `crictl`
(installed on the node); if `crictl`'s own configuration reaches no runtime, the known sockets of k3s/RKE2, MicroK8s,
containerd and CRI-O are tried.

## Application dependencies

The agent (1.3.0 or later) searches the application directories for lock files and installed packages of language
package managers, Go binaries and Java archives:

| Ecosystem | Files |
|---|---|
| npm | `package-lock.json`, `npm-shrinkwrap.json`, `yarn.lock`, `pnpm-lock.yaml` |
| PyPI | `poetry.lock`, `Pipfile.lock`, `requirements*.txt` (`==` pins), `site-packages`/`dist-packages` |
| Composer | `composer.lock`, `vendor/composer/installed.json` |
| RubyGems, crates.io, NuGet | `Gemfile.lock`, `Cargo.lock`, `packages.lock.json`, `*.deps.json` |
| Go, Maven | modules in Go binaries, `pom.properties` in `.jar`/`.war`/`.ear` |

The libraries are matched with OSV and shown on the **Applications** tab, apart from the server's own findings (no
score, SLA, notifications or compliance). The search runs in the background at most every 6 hours, only reads files,
skips `node_modules`, `.git` and caches and never follows symbolic links or crosses into another file system. Default
directories: `/var/www`, `/srv`, `/opt`, `/home`, `/usr/local/{bin,lib,share}` (Windows: `C:\inetpub`,
`C:\ProgramData`); `PATCHMAN_APP_PATHS` in `agent.env` replaces them, `PATCHMAN_APPS=false` turns the search off. API:
`GET /api/v1/hosts/{id}/applications`.

## SBOM export

**SBOM (CycloneDX)** and **SBOM (SPDX)** on the **Installed Packages** tab download a server's packages as a software
bill of materials with package URLs (purl): CycloneDX 1.6 also lists the server's vulnerabilities and their triage
state, SPDX 2.3 the packages and their relationships. The same buttons on the **Server Inventory** page download a
ZIP with one file per listed server; the API serves `GET /api/v1/hosts/{id}/sbom?format=cyclonedx|spdx`.

## Server groups

Servers are sorted into groups such as "Production", "Test" or "Database"; a server can be in several groups. Groups
are used in filters, schedules, reports, lists of packages not to update and group-based access.

## Software inventory

The **Software Inventory** page shows the server software recognized from packages (399 products): runtimes, web and
application servers, databases, message queues, mail, DNS and network services, VPN, identity, monitoring, security
tools, containers and virtualization, storage and backup, CI/CD, hosting panels and system tools.

- Installed and **running** services are told apart (systemd, OpenRC, Windows services).
- **Compare servers** shows the software of two servers side by side; **Change history** lists installed, removed and
  changed software.
- Products installed outside the package manager, such as cPanel, Plesk, DirectAdmin, LiteSpeed, CSF, IIS and SQL
  Server, are detected by the agent itself.
- Applications installed per site (WordPress sites, Laravel etc.) do not appear in the package inventory.

## End of life (EOL)

The support calendars of operating systems and software are updated once a day from endoflife.date (offline: the
built-in calendar, 127 products). Packages the distribution keeps maintaining with security updates (e.g. Ubuntu's
PHP) are marked **Maintained by the distribution** and raise no warning. The warning period is 90 days by default.

## Server standards and deviations

On **Compliance & Audit → Compliance Policies → Server Standards**, rules are defined for all servers or a group:
*must be installed*, *must not be installed*, *allowed release series*, *minimum version*, *must be running*. Version
rules are compared with the distribution's full package version, so backported security fixes produce no false
deviations. New deviations are notified and a matching update is suggested.

## Watched packages

Important packages such as nginx or mariadb are watched with the star; the dashboard shows on how many servers and in
which versions they are installed, and their vulnerabilities.
