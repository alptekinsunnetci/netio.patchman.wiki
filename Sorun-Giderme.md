# Sorun Giderme

🇹🇷 **Türkçe** · 🇬🇧 [[English|Troubleshooting]]

## Sunucu listede görünmüyor

1. Ajan hizmetinin çalıştığını kontrol edin: `systemctl status netio-patchman-agent` (Windows: `Get-Service netio-patchman-agent`).
2. Kayıtlara bakın: `journalctl -u netio-patchman-agent -n 50` (Windows: `C:\ProgramData\netio-patchman\agent.log`).
3. Sunucudan merkezi adrese erişimi deneyin: `curl -I https://patchman.your-domain/login`.
4. Kayıt anahtarının süresi veya kullanım sınırı dolmuş olabilir; yeni anahtar oluşturup kurulumu tekrarlayın.
5. Kurum içi sertifika kullanıyorsanız ajanın CA dosyasını tanımlayın (bkz. kurulum kılavuzu 3.3).

## Kaynak kullanımı "ilk ölçüm bekleniyor" olarak kalıyor

- Ajan sürümü 1.0.2 veya sonrası olmalıdır (Ajan Yönetimi sayfasında görünür). 1.0.1 ajanları ölçüm göndermez.
- **Sistem Ayarları → Genel → Kaynak izleme** aralığının 0 olmadığını kontrol edin.
- İlk ölçüm, ajanın ilk bağlantısından sonraki birkaç dakika içinde gelir.

## Güvenlik açığı bulunmuyor veya tarama hatası

- **Sistem Ayarları → Genel → Tarama durumu** bölümünde son tarama zamanını ve hatayı kontrol edin.
- Merkezi sunucunun `api.osv.dev` adresine HTTPS erişimi olmalıdır.
- İlk tarama KEV ve EPSS verilerini indirdiği için birkaç dakika sürebilir.
- Desteklenmeyen dağıtımlarda envanter ve güncellemeler yine görünür, açık eşleştirmesi yapılmaz.

## Güncelleme işi "kısmen başarılı" veya "başarısız"

İş sayfasındaki komut çıktısını okuyun. Sık nedenler: sabitlenmiş (hold) paketler, bağımlılık çakışmaları, depo erişim hataları, disk doluluğu. Sorunu giderdikten sonra **Kalanları yeniden dene** düğmesini kullanın.

## Panele erişilemiyor

```sh
docker compose ps
docker compose logs --tail 100 server
```

Veritabanı aktarımı veya şema güncellemesi başarısız olursa sunucu başlamaz; hata günlükte görünür.

## Parola veya telefon kaybı

```sh
docker compose exec server netio-patchman-server reset-password -email yonetici@your-domain
docker compose exec server netio-patchman-server reset-mfa -email yonetici@your-domain
```
