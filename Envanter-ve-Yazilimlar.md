# Envanter ve Yazılımlar

🇹🇷 **Türkçe** · 🇬🇧 [[English|Inventory-and-Software]]

## Sunucu envanteri

**Sunucu Envanteri** sayfası her sunucunun işletim sistemini, durumunu, kaynak kullanımını, güvenlik puanını, açık sayılarını ve bekleyen güncellemelerini gösterir. Liste durum, işletim sistemi, platform (sanal/fiziksel), grup ve puana göre süzülebilir; CSV olarak indirilebilir. Seçili sunucularda toplu güncelleme başlatılabilir.

![Sunucu envanteri](https://raw.githubusercontent.com/alptekinsunnetci/netio.patchman/main/docs/images/servers.png)

Sunucu sayfasındaki sekmeler: **Güvenlik Açıkları**, **Bekleyen Güncellemeler**, **Kurulu Paketler**, **Takip Edilenler**, **Yazılımlar**, **Konteynerler**, **Uygulamalar**, **Sağlık**, **İşlem Geçmişi**, **Sistem Bilgisi**.

## Konteynerler

Docker veya Podman çalışan Linux sunucularda ajan (1.2.0 ve sonrası), çalışan her konteynerin imajındaki işletim sistemini ve paket veritabanını (dpkg, distroless dahil; apk; rpm) okur, sunucu bunları bir sunucu gibi tarar. **Konteynerler** sekmesi konteynerleri imaja göre gruplar ve imajın açıklarını gösterir. Ajan konteynerlerin içinde hiçbir şey çalıştırmaz ve konteyner dışına çıkan sembolik bağlantıları izlemez. Konteyner bulguları ayrı tutulur: güvenlik puanına, SLA'lara, bildirimlere ve uyum raporlarına girmez; imaj yeniden oluşturularak giderilir. `agent.env` içinde `PATCHMAN_CONTAINERS=false` ile kapatılır.

containerd veya CRI-O kullanan Kubernetes düğümlerinde ajan (1.3.0 ve sonrası) pod konteynerlerini `crictl` ile bulur (düğümde kurulu olmalıdır); `crictl`'in kendi yapılandırması bir çalışma ortamına ulaşmazsa k3s/RKE2, MicroK8s, containerd ve CRI-O'nun bilinen soketleri denenir.

## Uygulama bağımlılıkları

Ajan (1.3.0 ve sonrası) uygulama dizinlerinde dil paket yöneticilerinin kilit dosyalarını ve kurulu paketlerini, Go ikili dosyalarını ve Java arşivlerini arar:

| Ekosistem | Dosyalar |
|---|---|
| npm | `package-lock.json`, `npm-shrinkwrap.json`, `yarn.lock`, `pnpm-lock.yaml` |
| PyPI | `poetry.lock`, `Pipfile.lock`, `requirements*.txt` (`==` ile sabitlenenler), `site-packages`/`dist-packages` |
| Composer | `composer.lock`, `vendor/composer/installed.json` |
| RubyGems, crates.io, NuGet | `Gemfile.lock`, `Cargo.lock`, `packages.lock.json`, `*.deps.json` |
| Go, Maven | Go ikili dosyalarındaki modüller, `.jar`/`.war`/`.ear` içindeki `pom.properties` |

Kütüphaneler OSV ile eşleştirilir ve **Uygulamalar** sekmesinde, sunucunun kendi bulgularından ayrı gösterilir (puan, SLA, bildirim ve uyum dışında). Arama arka planda en fazla 6 saatte bir yapılır, yalnızca dosya okur, `node_modules`, `.git` ve önbellekleri atlar, sembolik bağlantıları izlemez ve başka bir dosya sistemine geçmez. Varsayılan dizinler: `/var/www`, `/srv`, `/opt`, `/home`, `/usr/local/{bin,lib,share}` (Windows: `C:\inetpub`, `C:\ProgramData`); `agent.env` içindeki `PATCHMAN_APP_PATHS` bunların yerine geçer, `PATCHMAN_APPS=false` aramayı kapatır. API: `GET /api/v1/hosts/{id}/applications`.

## SBOM dışa aktarma

**Kurulu Paketler** sekmesindeki **SBOM (CycloneDX)** ve **SBOM (SPDX)** düğmeleri sunucunun paketlerini paket URL'leriyle (purl) yazılım malzeme listesi olarak indirir: CycloneDX 1.6 sunucunun açıklarını ve değerlendirme durumlarını da listeler, SPDX 2.3 paketleri ve ilişkilerini. **Sunucu Envanteri** sayfasındaki aynı düğmeler listelenen her sunucu için bir dosya içeren ZIP indirir; API `GET /api/v1/hosts/{id}/sbom?format=cyclonedx|spdx` ile sunar.

## Sunucu grupları

Sunucular "Üretim", "Test", "Veritabanı" gibi gruplara ayrılır; bir sunucu birden çok grupta olabilir. Gruplar süzgeçlerde, zamanlamalarda, raporlarda, güncellenmeyecek paket listelerinde ve grup bazlı yetkide kullanılır.

## Yazılım envanteri

**Yazılım Envanteri** sayfası paketlerden tanınan sunucu yazılımlarını gösterir (399 ürün): çalışma ortamları, web ve uygulama sunucuları, veritabanları, mesaj kuyrukları, e-posta, DNS ve ağ servisleri, VPN, kimlik, izleme, güvenlik araçları, konteyner ve sanallaştırma, depolama ve yedekleme, CI/CD, barındırma panelleri ve sistem araçları.

- Kurulu ve **çalışan** servisler ayrılır (systemd, OpenRC, Windows servisleri).
- **Sunucu karşılaştırma** iki sunucunun yazılımlarını yan yana gösterir; **Değişiklik geçmişi** kurulan, kaldırılan ve sürümü değişen yazılımları listeler.
- cPanel, Plesk, DirectAdmin, LiteSpeed, CSF, IIS ve SQL Server gibi paket yöneticisi dışında kurulan ürünleri ajan kendisi tespit eder.
- Siteye ayrı ayrı kurulan uygulamalar (WordPress siteleri, Laravel vb.) paket envanterinde görünmez.

## Destek bitişi (EOL)

İşletim sistemlerinin ve yazılımların destek takvimi endoflife.date verisinden günde bir kez güncellenir (çevrimdışında yerleşik takvim, 127 ürün). Dağıtımın kendisinin güvenlik güncellemesiyle sürdürdüğü paketler (ör. Ubuntu'nun PHP'si) **dağıtım bakımında** olarak işaretlenir ve uyarı üretmez. Uyarı süresi varsayılan 90 gündür.

## Sunucu standartları ve sapma

**Uyum ve Denetim → Uyum Politikaları → Sunucu Standartları** sayfasında tüm sunucular veya bir grup için kurallar tanımlanır: *kurulu olmalı*, *kurulu olmamalı*, *izin verilen sürüm serileri*, *en düşük sürüm*, *çalışıyor olmalı*. Sürüm kuralları dağıtımın tam paket sürümüyle karşılaştırılır, böylece geri taşınan güvenlik yamaları yanlış sapma üretmez. Yeni sapmalar bildirilir, uygun güncelleme önerilir.

## Takip edilen paketler

nginx, mariadb gibi önemli paketler yıldızla takibe alınır; gösterge panelinde kaç sunucuda, hangi sürümlerle kurulu oldukları ve açıkları görünür.
