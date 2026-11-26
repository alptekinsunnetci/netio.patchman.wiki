# Yedekleme ve Sürüm Yükseltme

🇹🇷 **Türkçe** · 🇬🇧 [[English|Backup-and-Upgrades]]

## Yeni sürüme geçme

```sh
cd netio.patchman
git pull
docker compose up -d --build
```

- Veritabanı şeması açılışta kendiliğinden güncellenir; öncesinde yedek alın.
- Ajanlar otomatik güncelleme açıksa yeni sürüme kendiliğinden geçer. İmzalı ajan güncellemelerinde önce yeni sürümü
  imzalayıp `/data/agent` klasörüne kopyalayın ([Ajan Kurulumu](Ajan-Kurulumu#i̇mzalı-ajan-güncellemeleri)).
- Yeni sürüm yayımlandığında yöneticiler panelde uyarı görür (isteğe bağlı e-posta).

### Panelden güncelleme (isteğe bağlı)

```sh
echo "COMPOSE_PROFILES=updater" >> .env
docker compose up -d --build
```

Ardından **Sistem Ayarları → Sunucu yapılandırması → Ürün sürümü → Şimdi güncelle**: güncelleyici `git pull --ff-only`, yedek, derleme, yeniden başlatma ve sağlık denetimini yapar. Panel adımları, geçen süreyi ve çıktıyı canlı gösterir. Yöneticiler diğer sayfalarda da o anki adımı görür. Sunucu yeniden başlarken panel kısa bir süre erişilemez; sayfa bitince kendiliğinden yenilenir ve sonucu gösterir. Güncelleyici Docker soketine eriştiği için yalnızca gerekiyorsa açın.

## Yedekleme

**Otomatik yedekleme** varsayılan olarak açıktır: her gün 02:30'da `/data/backups/` dizinine, en yeni 7 yedek saklanır. Ayarlar ve **Şimdi yedek al** düğmesi **Sistem Ayarları → Genel → Yedekleme** bölümündedir. Yedekler hangi veritabanı kullanılırsa kullanılsın SQLite dosyasıdır.

Elle yedek:

```sh
docker compose exec server netio-patchman-server backup -out /data/yedek.db
docker compose cp server:/data/yedek.db ./yedek-$(date +%Y%m%d).db
```

Geri yükleme:

```sh
docker compose stop server
docker compose run --rm --no-deps server restore -in /data/backups/<dosya>.db
docker compose start server
```

Yedeklerde SMTP parolası da bulunur; yedekleri buna göre koruyun ve düzenli olarak sunucu dışına kopyalayın.

## Yönetici parolası ve iki adımlı doğrulama

```sh
docker compose exec server netio-patchman-server reset-password -email yonetici@your-domain
docker compose exec server netio-patchman-server reset-mfa -email yonetici@your-domain
```
