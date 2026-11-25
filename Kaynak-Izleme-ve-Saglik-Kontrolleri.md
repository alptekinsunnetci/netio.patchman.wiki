# Kaynak İzleme ve Sağlık Kontrolleri

🇹🇷 **Türkçe** · 🇬🇧 [[English|Resource-Monitoring-and-Health-Checks]]

## Kaynak izleme

Ajanlar belirli aralıkla (varsayılan 5 dakika) **işlemci kullanımı**, yük ortalaması, **bellek**, **takas alanı** ve tüm yerel **disklerin** doluluğunu kendiliğinden bildirir. Bunun için hiçbir kontrol tanımlamak gerekmez. Ajan 1.0.2 veya sonrası gerekir.

- **Sunucu sayfası → Sağlık:** Güncel değerler ve son 24 saat / 7 gün / 30 gün için işlemci, bellek ve en dolu disk grafikleri. Ölçümler 30 gün saklanır.
- **Sunucu listesi:** **Kaynaklar** sütununda işlemci, RAM ve disk; sınıra yaklaşan değerler turuncu, aşanlar kırmızı.
- **Prometheus:** `netio_patchman_host_cpu_used_percent`, `netio_patchman_host_memory_used_percent`, `netio_patchman_host_disk_used_percent` vb.

![Kaynak kullanımı](https://raw.githubusercontent.com/alptekinsunnetci/netio.patchman/main/docs/images/health.png)

### Otomatik uyarı sınırları

| Kaynak | Varsayılan sınır |
|---|---|
| Disk doluluğu (her dosya sistemi) | %90 |
| Bellek kullanımı | %95 |
| İşlemci kullanımı | %90 |

Bir sınır **art arda iki ölçümde** aşılırsa bir kez bildirim gönderilir; düzeldiğinde de bildirilir. Sınırlar ve ölçüm aralığı **Sistem Ayarları → Genel → Kaynak izleme** bölümünden değiştirilir; 0 sınırı kapatır. Ağ dosya sistemleri (NFS, CIFS) ölçülmez.

## Ek sağlık kontrolleri

**Sistem Ayarları → Sağlık kontrolleri** sayfasında tüm sunuculara, bir gruba veya tek sunucuya uygulanan ek kontroller tanımlanabilir:

| Tür | Kontrol |
|---|---|
| HTTP/HTTPS | Adres beklenen durum koduyla (isteğe bağlı metinle) yanıt veriyor mu |
| TCP bağlantı noktası | Bağlantı kabul ediliyor mu |
| Servis | Servis çalışıyor mu |
| CPU, bellek ve disk | Sunucuya veya gruba özel sınırlar |
| Yerel komut (health.d) | Sunucudaki betik 0 ile çıkıyor mu |

Kontroller ölçüm aralığıyla, ayrıca güncellemelerden önce ve sonra çalışır. Önceden başarısız kontrolde güncelleme yapılmaz; güncellemeden sonra bozulan kontrol işi başarısız sayar.

### Yerel komut kontrolleri

Panel ajana komut satırı gönderemez. Özel bir kontrol için betiği sunucuya koyun ve panelde yalnızca dosya adını yazın:

```text
/etc/netio-patchman/health.d/<ad>                       (Linux: root:root, 0755)
C:\ProgramData\netio-patchman\health.d\<ad>.ps1 | .cmd   (Windows)
```

Dosya ve dizin root'a ait olmalı, grup veya diğer kullanıcılar yazamamalıdır; aksi halde ajan betiği çalıştırmaz. Çıkış kodu 0 başarılı demektir.
