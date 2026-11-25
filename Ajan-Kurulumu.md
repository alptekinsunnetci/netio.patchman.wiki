# Ajan Kurulumu

🇹🇷 **Türkçe** · 🇬🇧 [[English|Agent-Installation]]

Ajan, yönetilen sunucuda çalışan küçük bir programdır. Port açmaz; merkezi sunucuya HTTPS ile bağlanır, envanteri gönderir ve sıradaki işleri alır.

## Linux

1. Panelde **Ajan Yönetimi** sayfasından bir **kayıt anahtarı** oluşturun. Anahtar yalnızca bir kez gösterilir; süre ve kullanım sınırı verebilirsiniz.
2. Aynı sayfada sunucunun dağıtımını seçin. Komut buna göre oluşur (Debian ve Alpine'de `wget`, diğerlerinde `curl`; root değilseniz **sudo ile çalıştır**).
3. Komutu yönetilecek sunucuda çalıştırın:

```sh
curl -fsSL https://patchman.your-domain/downloads/install-agent.sh | \
  sudo sh -s -- --server-url https://patchman.your-domain --token <KAYIT-ANAHTARI>
```

Sunucu birkaç saniye içinde **Sunucu Envanteri** sayfasında görünür ve ilk tarama başlar.

| Konu | Ayrıntı |
|---|---|
| Program | `/usr/local/bin/netio-patchman-agent` |
| Yapılandırma | `/etc/netio-patchman/agent.env` |
| Hizmet | systemd: `netio-patchman-agent.service`; OpenRC (Alpine): `/etc/init.d/netio-patchman-agent` |
| Kayıtlar | `journalctl -u netio-patchman-agent -f` |

![Ajan yönetimi](https://raw.githubusercontent.com/alptekinsunnetci/netio.patchman/main/docs/images/agents.png)

## Windows

Ajan Yönetimi sayfasında **Windows / Windows Server (PowerShell)** seçeneğini seçin ve oluşan komutu yönetici olarak açılan PowerShell'de çalıştırın:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -Command "[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; & ([scriptblock]::Create((irm 'https://patchman.your-domain/downloads/install-agent.ps1').TrimStart([char]65279))) -ServerUrl 'https://patchman.your-domain' -Token '<KAYIT-ANAHTARI>'"
```

| Konu | Ayrıntı |
|---|---|
| Program | `C:\Program Files\netio-patchman\netio-patchman-agent.exe` |
| Yapılandırma | `C:\ProgramData\netio-patchman\agent.env` (yalnızca SYSTEM ve Administrators) |
| Hizmet | `netio-patchman-agent` (otomatik başlatma, hata durumunda yeniden başlatma) |
| Kayıtlar | `C:\ProgramData\netio-patchman\agent.log` |

## Ajan seçenekleri

`agent.env` içinde (değiştirdikten sonra hizmeti yeniden başlatın):

| Değişken | Açıklama |
|---|---|
| `PATCHMAN_SERVER_URL` | Merkezi sunucu adresi |
| `PATCHMAN_CA_FILE` | Kurum içi sertifika otoritesinin PEM dosyası |
| `PATCHMAN_REMOTE_UPDATES` | `false` ise panelden güncelleme işi çalıştırılmaz (yalnızca envanter) |
| `PATCHMAN_AUTO_UPDATE` | Ajanın kendini güncellemesi (varsayılan açık) |
| `PATCHMAN_LOCALE` | Ajan iş mesajlarının dili |
| `PATCHMAN_WINGET` | Windows'ta winget programlarını listele ve güncelle (varsayılan açık) |

## Otomatik ajan güncellemesi

**Sistem Ayarları → Ajanlar → Ajanları otomatik olarak güncelle** açıksa (varsayılan), sunucunun dağıttığından farklı sürümdeki ajanlar bir sonraki bağlantıda yeni sürümü indirir, SHA-256 özetini doğrular ve yeniden başlar. Aynı anda en fazla 25 ajan güncellenir.

## Toplu dağıtım, çevrimdışı kurulum, kaldırma

Ansible ile toplu kurulum, internet erişimi olmayan sunucular (`--binary`, `-Binary`) ve kaldırma adımları için [kurulum kılavuzunun 4. bölümü](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/kurulum.md#4-ajan-kurulumu).
