# Bildirimler ve Entegrasyonlar

🇹🇷 **Türkçe** · 🇬🇧 [[English|Notifications-and-Integrations]]

## Bildirim merkezi ve e-posta

Bildirim merkezi yeni açıkları, ajan bağlantı durumunu, iş sonuçlarını, SLA'sı dolan bulguları, destek bitişlerini, kaynak uyarılarını ve sistem olaylarını gösterir. E-posta bildirimleri **Sistem Ayarları → Genel → E-posta** bölümünden ayarlanır (en düşük önem derecesi, özet eşiği, alıcılar). SMTP sunucusu **Sunucu yapılandırması** sayfasındadır.

**Yönetim özeti:** Aynı alıcılara haftalık (pazartesi 08:00) veya aylık (ayın 1'i, 08:00) PDF raporlu e-posta: güvenlik puanı, açık kritik/yüksek ve KEV CVE'leri, SLA aşımları, açılan ve giderilen bulgular, ortalama giderme süresi, güncelleme işlerinin sonuçları ve en riskli 10 sunucu; dönem başıyla karşılaştırmalı. **E-posta bildirimleri → Yönetim özeti** ile açılır; sayfanın altındaki panel özeti hemen gönderir veya PDF'i indirir.

## Bildirim kanalları

**Sistem Ayarları → Bildirim kanalları** sayfasından eklenir:

| Kanal | Gerekenler |
|---|---|
| Slack | Incoming Webhook adresi |
| Microsoft Teams | Workflows ile oluşturulan webhook adresi (Adaptive Card) |
| Telegram | Bot anahtarı ve sohbet kimliği |
| Webhook (JSON) | Kendi sisteminizin adresi; isteğe bağlı HMAC-SHA256 imzası |
| Jira | Adres, kullanıcı, API anahtarı, proje anahtarı |
| ServiceNow | Örnek adresi, kullanıcı, parola, tablo (varsayılan `incident`) |
| GLPI | REST API adresi, kullanıcı anahtarı, App-Token |
| Zabbix (trapper) | Zabbix sunucusu, host adı, öğe anahtarı |
| Syslog (SIEM) | Syslog sunucusu (`adres:port`), aktarım TLS (6514), TCP veya UDP (514), biçim RFC 5424 + JSON ya da CEF, isteğe bağlı özel sertifika yetkilisi |

Her kanal en düşük seviyeye (bilgi, uyarı, kritik) veya seçilen **olaylara** abone olur: kritik CVE, KEV, EOL, güncelleme başladı/başarılı/başarısız, geri dönüş, yeniden başlatma, sağlık ve kaynak uyarıları, SLA, puan, çevrimdışı sunucu, standart sapması, kademeli dağıtım, yazılım değişikliği. Başarısız gönderimler 5 sn, 30 sn ve 2 dk sonra yeniden denenir; kanal sayfasında teslimat geçmişi tutulur ve başarısız bir teslimat yeniden gönderilebilir.

### Syslog ve SIEM

Syslog kanalları bildirimleri RFC 5424 mesajı olarak (TCP ve TLS'de RFC 6587 uzunluk önekiyle) Splunk, QRadar, Wazuh, Graylog, Elastic veya rsyslog'a gönderir. **Denetim kayıtlarını da gönder** seçilirse her denetim kaydı (oturum açma, ayar değişikliği, başlatılan iş) `log audit` tesisiyle ayrıca iletilir. SIEM güvenilir bir ağda değilse TLS kullanın.

### Webhook imzası

İmza anahtarı girilirse:

- `X-Netio-Patchman-Signature: sha256=<hex>`: gövdenin HMAC-SHA256 imzası
- `X-Netio-Patchman-Signature-V2: t=<zaman>,sha256=<hex>`: `<zaman>.<gövde>` imzası; alıcı eski istekleri reddedebilir

Doğrulama örneği ve gövde alanları [docs/api.md](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/api.md#webhook-ve-kayıt-sistemleri) içinde.

## Grafana, Prometheus, Netdata, Zabbix

- **Prometheus:** `/metrics` adresi API anahtarıyla okunur. Bkz. [[REST API ve Prometheus|REST-API-ve-Prometheus]].
- **Grafana:** Prometheus verisinden pano oluşturulur.
- **Netdata:** `go.d/prometheus` toplayıcısı aynı adresi okur.
- **Zabbix:** Olaylar için Zabbix kanalı, durum metrikleri için HTTP agent öğesi.
