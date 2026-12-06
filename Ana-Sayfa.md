# netio.patchman

🇹🇷 **Türkçe** · 🇬🇧 [[English|Home]] · [Canlı demo](https://alptekinsunnetci.github.io/netio.patchman/demo/tr/dashboard.html)

**Linux ve Windows sunucular için merkezi güvenlik, güncelleme ve izleme yönetimi**

netio.patchman, yüzlerce Linux ve Windows sunucunun güvenlik açıklarını, bekleyen güncellemelerini, yazılım envanterini ve kaynak kullanımını tek bir panelden yönetmek için geliştirilmiş, kendi sunucunuzda çalışan (self-hosted) bir platformdur. Arayüz Türkçe, İngilizce, Almanca ve Rusça kullanılabilir. Bu wikinin her sayfası Türkçe ve İngilizce olarak vardır; sayfanın başındaki bayraklar dili değiştirir.

![Gösterge paneli](https://raw.githubusercontent.com/alptekinsunnetci/netio.patchman/main/docs/images/dashboard.png)

> [!WARNING]
> Yazılım olduğu gibi sunulur. Kullanımından doğan tüm risk kullanıcıya aittir; güncellemeleri önce test sunucularında deneyin ve düzenli yedek alın. Ayrıntılar README'deki [Sorumluluk reddi](https://github.com/alptekinsunnetci/netio.patchman/blob/main/README.tr.md#sorumluluk-reddi) bölümündedir.

## Neler yapar?

- **Güvenlik açığı taraması:** Kurulu paket sürümleri OSV.dev'deki dağıtım güvenlik verileriyle, Windows güncellemeleri Microsoft Security Update Guide ile eşleştirilir. CISA KEV ve FIRST EPSS ile önceliklendirilir.
- **Merkezi güncelleme:** Tek sunucuda, seçili sunucularda veya tüm filoda güvenlik güncellemeleri, tüm güncellemeler ya da seçili paketler. Ön izleme (dry-run), zamanlanmış bakım pencereleri, kademeli (canary) güncellemeler ve snapshot olmadan geri dönüş.
- **Kaynak izleme:** İşlemci, bellek, takas alanı ve disk kullanımı; 30 günlük grafikler ve otomatik uyarı sınırları.
- **Yazılım envanteri:** 399 sunucu yazılımı tanınır; destek bitiş (EOL) takibi, sunucu standartları ve sapma raporu.
- **Uyum ve denetim:** Tek raporlama motoru, ortak kanıt deposu, dört değerlendirme çerçevesi, sürümler ve PDF / CSV / JSON dışa aktarma ([[Uyum ve Denetim|Uyum-ve-Denetim]]).
- **Konteynerler, uygulamalar ve SBOM:** Çalışan Docker, Podman ve Kubernetes (containerd, CRI-O) konteynerlerinin imajları ile uygulamaların beraberinde getirdiği kütüphaneler (npm, PyPI, Composer, Maven, Go, RubyGems, crates.io, NuGet) güvenlik açıklarına karşı taranır; sunucunun paketleri CycloneDX veya SPDX olarak dışa aktarılır ([[Envanter ve Yazılımlar|Envanter-ve-Yazilimlar]]).
- **Çevrimdışı (air-gapped) mod:** Açık verisi internete çıkabilen bir makinede bir kez indirilir ve sunucu tarafından içe aktarılır ([[Kurulum|Kurulum]]).
- **Oturum açma:** Yerel hesaplar, tek oturum açma (OpenID Connect) ve grup eşlemeli LDAP/Active Directory; doğrulama uygulaması veya geçiş anahtarlarıyla iki adımlı doğrulama ([[Güvenlik Modeli|Guvenlik-Modeli]]).
- **Güvenlik puanı, bildirim kanalları** (Slack, Teams, Telegram, webhook, Jira, ServiceNow, GLPI, Zabbix, syslog/SIEM), PDF raporlu haftalık veya aylık **yönetim özeti**, **REST API** ve **Prometheus** metrikleri.

## Nasıl çalışır?

```
Ajan ──(HTTPS, ajan bağlanır)──▶ Merkezi sunucu ──▶ OSV.dev / CISA KEV / EPSS / MSRC
  ▲                                   │
  └────────── işler, ayarlar ◀────────┘          Tarayıcı ──▶ Panel
```

Ajan yönetilen sunucuda port açmaz. Belirli aralıklarla merkezi sunucuya bağlanır, envanteri gönderir ve sıradaki işleri alır. Merkezi sunucu Docker Compose ile PostgreSQL (veya SQLite) üzerinde çalışır.

## Başlarken

1. [[Kurulum]]: Merkezi sunucuyu Docker Compose ile kurun.
2. [[Ajan Kurulumu|Ajan-Kurulumu]]: Linux ve Windows sunuculara ajanı kurun.
3. [[Güvenlik Açıkları|Guvenlik-Aciklari]] ve [[Güncelleme Yönetimi|Guncelleme-Yonetimi]]: Açıkları önceliklendirip güncellemeleri uygulayın.

## Desteklenen sistemler

| Sistem | Envanter ve güncelleme | Güvenlik açığı taraması |
|---|---|---|
| Debian, Ubuntu ve türevleri (Mint, Pop!_OS, Raspberry Pi OS vb.) | apt | ✓ |
| AlmaLinux, Rocky Linux, Red Hat Enterprise Linux, Oracle Linux, CloudLinux | dnf / yum | ✓ |
| CentOS 7, CloudLinux 7, Oracle Linux 7 | yum | ✓ (Red Hat 7 ve TuxCare ELS verileriyle) |
| SUSE Linux Enterprise, openSUSE Leap | zypper | ✓ |
| Alpine Linux | apk | ✓ |
| CentOS Stream, Amazon Linux, Fedora ve diğerleri | ✓ | — |
| Windows Server 2016-2025, Windows 10 ve 11 (x64) | Windows Update | ✓ |

Ayrıntılı liste ve dağıtım eşlemeleri için [README](https://github.com/alptekinsunnetci/netio.patchman/blob/main/README.tr.md)'deki **Desteklenen sistemler** bölümüne bakın.

## Belgeler

| Belge | İçerik |
|---|---|
| [README (Türkçe)](https://github.com/alptekinsunnetci/netio.patchman/blob/main/README.tr.md) · [English](https://github.com/alptekinsunnetci/netio.patchman#readme) | Özellikler, hızlı kurulum, yapılandırma |
| [docs/mimari-ve-guvenlik.md](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/mimari-ve-guvenlik.md) · [English](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/architecture-and-security.md) | Mimari, güven sınırları, tehdit modeli, sıkılaştırma listesi |
| [docs/kurulum.md](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/kurulum.md) · [English](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/installation.md) | Kurulum ve işletim kılavuzu |
| [docs/kullanim.md](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/kullanim.md) · [English](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/usage.md) · [Deutsch](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/usage.de.md) · [Русский](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/usage.ru.md) | Kullanım kılavuzu |
| [docs/api.md](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/api.md) · [English](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/api.en.md) | REST API, Prometheus, entegrasyonlar |

## Katkı ve iletişim

- **Canlı demo:** Hiçbir şey kurmadan paneli örnek verilerle deneyin: [Türkçe](https://alptekinsunnetci.github.io/netio.patchman/demo/tr/dashboard.html) · [English](https://alptekinsunnetci.github.io/netio.patchman/demo/en/dashboard.html).
- **Katkı:** [Katkı rehberi](https://github.com/alptekinsunnetci/netio.patchman/blob/main/CONTRIBUTING.tr.md) (geliştirme ortamı, testler, CI, kurallar) · [yeni başlayanlar için konular](https://github.com/alptekinsunnetci/netio.patchman/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) · [özellik isteği](https://github.com/alptekinsunnetci/netio.patchman/issues/new?template=feature_request.yml).
- **Güvenlik açığı bildirimi:** Herkese açık bir konu açmadan özel olarak bildirin: [güvenlik politikası](https://github.com/alptekinsunnetci/netio.patchman/blob/main/SECURITY.md#türkçe-özet).
- [Davranış kuralları](https://github.com/alptekinsunnetci/netio.patchman/blob/main/CODE_OF_CONDUCT.md#davranış-kuralları) · [Sürümler](https://github.com/alptekinsunnetci/netio.patchman/releases)
