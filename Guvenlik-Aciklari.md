# Güvenlik Açıkları

🇹🇷 **Türkçe** · 🇬🇧 [[English|Vulnerabilities]]

## Nasıl tespit edilir?

- **Linux:** Kurulu paket sürümleri [OSV.dev](https://osv.dev) üzerinden dağıtımların resmî güvenlik verileriyle eşleştirilir. Debian, Ubuntu ve Alpine'de kaynak paket, RPM dağıtımlarında epoch'lu ikili paket sürümü kullanılır.
- **Windows:** Bekleyen her KB'nin düzelttiği CVE'ler Microsoft Security Update Guide'dan alınır; geride kalan sunucularda yerini aldığı eski güncellemeler de hesaba katılır.
- **Önceliklendirme:** CISA Known Exploited Vulnerabilities (KEV) kataloğundaki açıklar ayrıca işaretlenir; FIRST EPSS puanı (30 gün içinde istismar olasılığı) her açıkta gösterilir.
- Açık başlıkları, açıklamalar ve CVSS puanları kaynağındaki haliyle gösterilir; çevrilmez.

![Güvenlik açıkları](https://raw.githubusercontent.com/alptekinsunnetci/netio.patchman/main/docs/images/vulnerabilities.png)

## Önem derecesi

Sıra: resmî CVE kaydından hesaplanan CVSS v3 → dağıtımın CVSS v3 puanı → dağıtımın nitel derecesi (Ubuntu priority, Debian urgency, Red Hat) → CVSS v2 → bilinmiyor.

## Çözüm durumları

| Durum | Anlamı |
|---|---|
| Açık | Henüz ele alınmadı |
| İşlemde | Üzerinde çalışılıyor |
| Risk kabul edildi | Süreli kabul (30/90/180/365 gün); süre dolunca bulgu yeniden açılır |
| Hatalı tespit | Yanlış pozitif |
| Çözüldü | Paket güncellenince kendiliğinden |

## Risk kabul kuralları

Tekrar eden kararlar **Risk kabul kuralları** sayfasında bir kez verilir: kural CVE'leri ve/veya paketleri (`CVE-2024-*`, `linux-*` gibi kalıplar), isteğe bağlı olarak bir sunucu grubunu ve en yüksek önem derecesini, durumu (Risk Kabul Edildi veya Hatalı Tespit), gerekçeyi ve süreyi belirtir. Elle karar verilmemiş tüm açık bulgulara, sonradan bulunanlar da dahil, uygulanır. Aktif olarak istismar edilen (KEV) açıklar kural açıkça dahil etmedikçe kapsam dışıdır. Duraklatılan kural yeni bulgu almaz; silinen kuralın işaretlediği bulgular yeniden açılır. Her değişiklik denetim kaydına yazılır.

## Düzeltme süreleri (SLA)

Önem derecesine göre gün sayısı (varsayılan kritik 15, yüksek 30, orta 90, düşük 180). Süresi geçen bulgular işaretlenir, gösterge panelinde ve raporda yer alır, bildirim gönderilir.

## Güvenlik puanı

Her sunucu, grup ve filo için 0-100 puan (yüksek = iyi). Kesintiler: açık CVE'ler (önem derecesi, KEV, EPSS ve SLA'ya göre; bir CVE yalnızca bir kez, en yüksek ölçütle), desteği bitmiş işletim sistemi ve yazılımlar, bir açığa bağlanmamış güvenlik güncellemeleri. Ağırlıklar **Sistem Ayarları → Güvenlik skoru** sayfasından değiştirilir.

## Uyum ve denetim raporları

Denetimler için raporlar **Uyum ve Denetim** bölümünde üretilir: bir veya birden çok değerlendirme çerçevesi, ortak ve özet zinciriyle korunan bir kanıt deposu, sürümler, manuel incelemeler ve PDF / CSV / JSON dışa aktarma. Raporlar teknik kanıtlara dayanır; sertifika veya uygunluk beyanı değildir. Ayrıntılar: [[Uyum ve Denetim|Uyum-ve-Denetim]].
