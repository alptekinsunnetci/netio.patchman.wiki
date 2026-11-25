# Uyum ve Denetim

🇹🇷 **Türkçe** · 🇬🇧 [[English|Compliance-and-Audit]]

Denetime giren kuruluşların ihtiyaç duyduğu raporlar tek bir yerden üretilir: kenar çubuğundaki **Uyum ve Denetim**
grubu. Çerçeve başına ayrı menü veya rapor sistemi yoktur: tek raporlama motoru, tek ortak kanıt deposu ve her çerçeve
için ayrı kontrol değerlendirmesi vardır.

> [!NOTE]
> Raporlar otomatik toplanan teknik kanıtlara dayanır; bir sertifika veya uygunluk beyanı değildir. Değerlendirme ve
> karar denetçiye aittir. Bu not her raporda ve her dışa aktarımda yer alır.

| Bölüm | İçerik |
|---|---|
| **Genel Bakış** | Son raporlar ve kontrol sonuçları, kanıt deposunun büyüklüğü, kanıt toplamanın başladığı tarih |
| **Uyum Raporları** | Rapor oluşturma, sürümler, incelemeler, kesinleştirme, PDF / CSV / JSON dışa aktarma |
| **Denetim Kanıtları** | Ortak kanıt deposu: arama, ayrıntı, özetler, kaydın desteklediği kontroller; manuel kanıt ekleme |
| **Denetim Geçmişi** | Rapor sürümleri, kullanıcı denetim kaydı (yöneticiler), kanıt zincirinin bütünlük denetimi |
| **Uyum Politikaları** | Etkin çerçeveler, otomatik ölçümlerin eşikleri, kontrol uygulanabilirliği, sunucu standartları |

## Değerlendirme çerçeveleri

Kontrol kimlikleri ve açıklamaları netio.patchman'in kendi metinleridir; hiçbir standardın metni kopyalanmaz.

| Çerçeve | Kapsam | Kontrol |
|---|---|---|
| Bilgi güvenliği yönetimi denetimleri (`isms`) | Varlık envanteri, açık yönetimi, yapılandırma, değişiklik, kayıt, izleme, yedekleme, erişim, yaşam döngüsü, risk, politikalar | 12 |
| BT temel koruma denetimleri (`baseline`) | Yama ve değişiklik yönetimi; Linux sunucular, Windows sunucular ve Windows istemciler için ayrı kontroller | 12 |
| BT hizmet yönetimi değerlendirmeleri (`itsm`) | Değişiklik, sürüm ve dağıtım, yapılandırma ve varlık yönetimi, izleme, hizmet seviyeleri | 8 |
| Genel güvenlik ve yama uyumu (`general`) | Ölçülebilir hedefli temel güvenlik ve güncelleme kontrolleri | 12 |

Birden çok çerçeve seçildiğinde kanıtlar ve ölçümler bir kez hesaplanır, her çerçeve kendi kontrolleriyle ayrı
değerlendirilir ve sonuç tek bir rapordur. Örneğin başarıyla kurulan bir Windows güvenlik güncellemesi tek bir kanıt
kaydıdır ve aynı raporda dört çerçevenin ilgili kontrollerinde (açık yönetimi, yama yönetimi, değişiklik, güncelleme
başarısı) kendi ilgisiyle (birincil veya destekleyici) yer alır.

## Kanıt deposu

Kanıtlar sunucu çalışırken her dakika mevcut kayıtlardan toplanır: güncelleme ve değişiklik işleri, çözülen açıklar,
denetim kaydı, standart sapmaları, yedekler, günlük envanter ve kullanıcıların eklediği manuel kanıtlar (politika ve
süreç belgelerinin başlığı, tarihi ve yeri). Ayrıca her sunucunun günlük durumu saklanır; böylece işler ve çözülen
bulgular saklama süresiyle silindikten sonra da 12 aylık bir denetim dönemi raporlanabilir.

- Kayıtlar değişmez. Her kaydın SHA-256 özeti içeriğini ve bir önceki kaydın özetini kapsar (özet zinciri); bir kayıt
  değiştirilir veya silinirse **Denetim Geçmişi → Kanıt bütünlüğü** bunu gösterir.
- Kanıt saklama süresi operasyonel verilerden bağımsızdır (varsayılan 1095 gün, en az 400). Kesin rapor sürümlerinin
  kullandığı kanıtlar hiç silinmez.
- İlk çalıştırmada henüz silinmemiş eski kayıtlar da aktarılır ve **Geriye dönük** olarak işaretlenir.

## Rapor, sürüm ve dışa aktarma

**Uyum Raporları → Yeni rapor**: başlık, çerçeveler, denetim dönemi (son 30/90 gün, son çeyrek, son 12 ay, geçen yıl
veya en çok 731 günlük özel aralık), kapsam (tüm sunucular veya bir grup) ve isteğe bağlı platformlar seçilir.

- Her oluşturma yeni bir **sürüm** açar; eski sürümler değişmeden kalır. Büyük bir filoda sürüm birkaç saniye içinde
  hazır olmazsa arka planda tamamlanır ve listede **Oluşturuluyor…** olarak görünür.
- Yöneticiler her kontrol için **manuel inceleme** kaydeder; inceleme otomatik sonucun yanında saklanır, onu değiştirmez.
- **Sürümü kesinleştir** sürümü ve incelemelerini dondurur; kesin sürüm ayrı bir SHA-256 ile korunur.
- Dışa aktarımlar saklanan sürümden üretilir: **PDF** (sunucuda, sayfa altında sürüm özeti), **CSV** (ZIP içinde özet,
  kontroller, ölçümler, eksikler, varlıklar, kanıtlar) ve **JSON** (tüm kanıtlar özetleriyle).

## Yetkiler

Tüm roller raporları ve kanıtları görür ve dışa aktarır. Rapor ve yeni sürüm oluşturmak, manuel kanıt eklemek
operatörlere ve yöneticilere; inceleme, kesinleştirme, silme ve politika değişiklikleri yöneticilere açıktır. Gruba
göre sınırlı kullanıcılar yalnızca kendi gruplarından biri için rapor oluşturur ve kendi sunucularının kanıtlarını görür.

Ayrıntılar: [Kullanım kılavuzu, Uyum ve Denetim](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/kullanim.md#uyum-ve-denetim) ·
[English](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/usage.md#compliance--audit) ·
API: `/api/v1/compliance/...` ([[REST API ve Prometheus|REST-API-ve-Prometheus]])
