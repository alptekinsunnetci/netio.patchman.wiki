# REST API ve Prometheus

🇹🇷 **Türkçe** · 🇬🇧 [[English|REST-API-and-Prometheus]]

## Anahtar

**Profilim → API anahtarları** bölümünden anahtar oluşturun (`npat_...`, yalnızca bir kez gösterilir). Anahtar oluşturan kullanıcının rolü ve sunucu erişimiyle çalışır; salt okunur anahtarlar hiçbir şeyi değiştiremez. Her istekte:

```
Authorization: Bearer npat_...
```

## Uç noktalar (özet)

| Yöntem | Yol | Açıklama |
|---|---|---|
| GET | `/api/v1/hosts` | Sunucular (süzgeç: `q`, `status`, `os`, `group`, `platform`) |
| GET | `/api/v1/hosts/{id}` | Tek sunucu |
| GET | `/api/v1/hosts/{id}/findings` | Sunucunun açıkları |
| GET | `/api/v1/hosts/{id}/updates` | Bekleyen güncellemeler |
| GET | `/api/v1/hosts/{id}/software` | Tanınan yazılımlar ve servisler |
| GET | `/api/v1/hosts/{id}/health` | Kaynak kullanımı ve kontrollerin durumu |
| GET | `/api/v1/hosts/{id}/score` | Güvenlik puanı ve ayrıntısı |
| GET | `/api/v1/hosts/{id}/containers` | Çalışan konteynerler, imajları ve imaj açıkları |
| GET | `/api/v1/hosts/{id}/sbom` | SBOM (`format=cyclonedx` veya `spdx`) |
| POST | `/api/v1/hosts/{id}/jobs` | İş başlat (yazma yetkili anahtar) |
| GET | `/api/v1/vulnerabilities` | Filodaki açıklar |
| GET | `/api/v1/vulnerabilities/{cve}` | Açık ayrıntısı |
| GET | `/api/v1/compliance/reports`, `/api/v1/compliance/reports/{id}/versions/{n}`, `/api/v1/compliance/evidence` | Uyum raporları, sürümler ve kanıtlar |
| GET | `/api/v1/software`, `/api/v1/eol`, `/api/v1/drift`, `/api/v1/rollouts`, `/api/v1/groups`, `/api/v1/jobs` | Diğer listeler |

Örnek:

```sh
curl -s -H "Authorization: Bearer $KEY" "https://patchman.your-domain/api/v1/vulnerabilities?overdue=1&sort=epss"
curl -s -X POST -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" \
  -d '{"type":"upgrade_security"}' "https://patchman.your-domain/api/v1/hosts/12/jobs"
```

Tüm alanlar ve iş türleri: [docs/api.md](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/api.md).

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

Önemli metrikler: `netio_patchman_hosts`, `netio_patchman_vulnerabilities`, `netio_patchman_findings_overdue`, `netio_patchman_updates_pending`, `netio_patchman_security_score`, `netio_patchman_eol`, `netio_patchman_host_up`, `netio_patchman_host_vulnerabilities`, `netio_patchman_host_cpu_used_percent`, `netio_patchman_host_memory_used_percent`, `netio_patchman_host_disk_used_percent`, `netio_patchman_host_health_failing`.

Örnek uyarı:

```yaml
- alert: DiskDoluyor
  expr: netio_patchman_host_disk_used_percent > 90
  for: 15m
```
