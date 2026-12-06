# Kurulum

🇹🇷 **Türkçe** · 🇬🇧 [[English|Installation]]

Merkezi sunucu Docker Compose ile kurulur. Compose dosyası uygulamayı ve bir PostgreSQL 17 veritabanını birlikte çalıştırır.

## Gereksinimler

- Docker Engine 24+ ve Docker Compose v2.24+ yüklü bir Linux sunucu ve `git`.
- İlk derleme için internet erişimi. Güvenlik verileri için `api.osv.dev` ve `www.cisa.gov` adreslerine HTTPS erişimi. İnternet erişimi olmayan ortamlar için [kurulum kılavuzunun 8. bölümü](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/kurulum.md#8-internet-erişimi-olmayan-ortamlar).
- Önerilen kaynak: 100 sunucuya kadar 1 çekirdek, 1 GB bellek, 5 GB disk.

Docker yoksa resmî betikle kurabilirsiniz: `curl -fsSL https://get.docker.com | sudo sh`

## Adımlar

```sh
git clone https://github.com/alptekinsunnetci/netio.patchman.git
cd netio.patchman
cp .env.example .env       # isteğe bağlı: PATCHMAN_BASE_URL=https://patchman.your-domain
docker compose up -d --build
docker compose ps          # STATUS sütununda "healthy" görünmeli
```

1. Tarayıcıda `http://<sunucu-adresi>:8080` adresini açın. Veritabanı boş olduğu için **İlk Kurulum** sayfası açılır; yönetici hesabını oluşturun.
2. **Sistem Ayarları → Sunucu yapılandırması** sayfasında **Sunucu adresi**ni ajanların erişeceği dış adres olarak girin (ör. `https://patchman.your-domain`). Ajan kurulum komutu bu adresi kullanır.
3. E-posta bildirimleri için aynı sayfada SMTP sunucusunu tanımlayın ve deneme e-postası gönderin.

Sonraki adım: [[Ajan Kurulumu|Ajan-Kurulumu]].

## HTTPS ve ters vekil

Ajanlar ve tarayıcılar sunucuya HTTPS ile bağlanmalıdır. Önerilen yöntem nginx, Caddy veya HAProxy gibi bir ters vekildir. Ters vekil kullanıyorsanız panelde **Ters vekil başlıklarına güven** seçeneğini açın (`PATCHMAN_TRUST_PROXY=true`).

nginx örneği:

```nginx
location / {
    proxy_pass http://127.0.0.1:8080;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    client_max_body_size 64m;
}
```

- Ters vekil aynı makinedeyse `.env` içine `PATCHMAN_PUBLISH_PORT=127.0.0.1:8080` yazın; panel dışarıya şifresiz açılmaz.
- Plesk, Caddy ve sunucunun TLS'i kendisinin sonlandırması için [kurulum kılavuzunun 3. bölümü](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/kurulum.md#3-tls-ve-ters-vekil).

## Veritabanı

| Seçenek | Ayar |
|---|---|
| Compose'daki PostgreSQL (varsayılan) | Ek ayar gerekmez; parola ilk açılışta üretilir |
| SQLite | `.env`: `PATCHMAN_DATABASE_URL=sqlite` |
| Dış PostgreSQL | `.env`: `PATCHMAN_DATABASE_URL=postgres://kullanıcı:parola@sunucu:5432/veritabanı?sslmode=require` |

Eski bir SQLite kurulumu ilk açılışta boş PostgreSQL'e kendiliğinden aktarılır.

## Yapılandırma

Ayarların çoğu panelden yapılır ve yeniden başlatma gerektirmez. `.env` dosyasındaki `PATCHMAN_*` değişkenleri yalnızca ilk değerleri verir. Tüm seçenekler [.env.example](https://github.com/alptekinsunnetci/netio.patchman/blob/main/.env.example) dosyasında açıklamalarıyla yer alır.

| Değişken | Açıklama |
|---|---|
| `PATCHMAN_BASE_URL` | Panelin ve ajanların kullandığı dış adres |
| `PATCHMAN_PUBLISH_PORT` | Docker'ın yayınladığı port (`127.0.0.1:8899` biçimi yalnızca yerel arabirim) |
| `PATCHMAN_TIMEZONE` | Görüntüleme ve zamanlama saat dilimi (varsayılan `Europe/Istanbul`) |
| `PATCHMAN_LOCALE` | Varsayılan dil: `tr-TR`, `en-US`, `de-DE`, `ru-RU` |
| `PATCHMAN_DATABASE_URL` | PostgreSQL adresi veya `sqlite` |
| `PATCHMAN_OSV_URL`, `PATCHMAN_KEV_URL`, `PATCHMAN_EPSS_URL`, `PATCHMAN_MSRC_URL`, `PATCHMAN_EOL_URL` | Veri kaynakları; `off` ile kapatılır |
| `PATCHMAN_OFFLINE` | Çevrimdışı mod: yalnızca `/data/offline` klasöründen içe aktarılan veriyle eşleştirme (aşağıya bakın) |
| `PATCHMAN_SMTP_*` | E-posta sunucusu |

## Çevrimdışı (air-gapped) mod

İnternet erişimi yoksa **Sistem Ayarları → Sunucu yapılandırması** sayfasında **Çevrimdışı mod**'u açın (ya da `PATCHMAN_OFFLINE=true`). Sunucu bu durumda OSV, CISA KEV, EPSS, Microsoft ve endoflife.date'e istek göndermez, içe aktarılan veriyle eşleştirir:

```sh
# internete çıkabilen bir makinede (aynı sürüm):
netio-patchman-server offline-download -out ./offline -ecosystems "Debian,Ubuntu,npm"
# sunucuda (Docker Compose):
docker compose cp ./offline/. server:/data/offline
```

Panel, kurulumunuzun kullandığı ekosistemlerle indirme komutunu, içe aktarılan dosyaları ve **Şimdi içe aktar** düğmesini gösterir. Veriyi düzenli olarak (ör. haftada bir) yenileyin. Ayrıntılar: [kurulum kılavuzu, bölüm 8.1](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/kurulum.md#81-çevrimdışı-mod).
