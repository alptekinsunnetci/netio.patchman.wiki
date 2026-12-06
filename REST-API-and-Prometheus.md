# REST API and Prometheus

🇬🇧 **English** · 🇹🇷 [[Türkçe|REST-API-ve-Prometheus]]

## Key

Create a key under **My Profile → API keys** (`npat_...`, shown only once). A key works with the role and server access
of the user who created it; read-only keys cannot change anything. With every request:

```
Authorization: Bearer npat_...
```

## Endpoints (summary)

| Method | Path | Description |
|---|---|---|
| GET | `/api/v1/hosts` | Servers (filters: `q`, `status`, `os`, `group`, `platform`) |
| GET | `/api/v1/hosts/{id}` | One server |
| GET | `/api/v1/hosts/{id}/findings` | The server's vulnerabilities |
| GET | `/api/v1/hosts/{id}/updates` | Pending updates |
| GET | `/api/v1/hosts/{id}/software` | Recognized software and services |
| GET | `/api/v1/hosts/{id}/health` | Resource usage and state of the checks |
| GET | `/api/v1/hosts/{id}/score` | Security score and its breakdown |
| GET | `/api/v1/hosts/{id}/containers` | Running containers, their images and image vulnerabilities |
| GET | `/api/v1/hosts/{id}/sbom` | SBOM (`format=cyclonedx` or `spdx`) |
| POST | `/api/v1/hosts/{id}/jobs` | Start a job (key with write access) |
| GET | `/api/v1/vulnerabilities` | Vulnerabilities in the fleet |
| GET | `/api/v1/vulnerabilities/{cve}` | Vulnerability details |
| GET | `/api/v1/compliance/reports`, `/api/v1/compliance/reports/{id}/versions/{n}`, `/api/v1/compliance/evidence` | Compliance reports, versions and evidence |
| GET | `/api/v1/software`, `/api/v1/eol`, `/api/v1/drift`, `/api/v1/rollouts`, `/api/v1/groups`, `/api/v1/jobs` | Other lists |

Example:

```sh
curl -s -H "Authorization: Bearer $KEY" "https://patchman.your-domain/api/v1/vulnerabilities?overdue=1&sort=epss"
curl -s -X POST -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" \
  -d '{"type":"upgrade_security"}' "https://patchman.your-domain/api/v1/hosts/12/jobs"
```

All fields and job types: [docs/api.en.md](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/api.en.md).

## Prometheus

```yaml
scrape_configs:
  - job_name: netio-patchman
    scheme: https
    scrape_interval: 60s
    authorization:
      credentials: npat_...
    static_configs:
      - targets: ["patchman.your-domain"]
```

Important metrics: `netio_patchman_hosts`, `netio_patchman_vulnerabilities`, `netio_patchman_findings_overdue`,
`netio_patchman_updates_pending`, `netio_patchman_security_score`, `netio_patchman_eol`, `netio_patchman_host_up`,
`netio_patchman_host_vulnerabilities`, `netio_patchman_host_cpu_used_percent`, `netio_patchman_host_memory_used_percent`,
`netio_patchman_host_disk_used_percent`, `netio_patchman_host_health_failing`.

Example alert:

```yaml
- alert: DiskFillingUp
  expr: netio_patchman_host_disk_used_percent > 90
  for: 15m
```
