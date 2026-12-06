# Güncelleme Yönetimi

🇹🇷 **Türkçe** · 🇬🇧 [[English|Update-Management]]

## Güncelleme işleri

Panelden başlatılan her işlem bir iştir: **güvenlik güncellemeleri**, **tüm güncellemeler**, **seçili paketler**, **servisleri yeniden başlat**, **sunucuyu yeniden başlat**, **envanteri yenile**. İşler ajanın bir sonraki bağlantısında (varsayılan en geç bir dakika) çalışır; iş sayfasında komut çıktısı ve çıkış kodu görünür.

![Güncelleme işi](https://raw.githubusercontent.com/alptekinsunnetci/netio.patchman/main/docs/images/job.png)

**Doğrulama:** Ajan güncellemeden önce ve sonra bekleyen güncellemeleri yeniden okur. Tüm hedefler güncellendiyse iş *başarılı*, bir kısmı kaldıysa *kısmen başarılı*, hiçbiri güncellenmediyse *başarısız* olur. **Kalanları yeniden dene** yalnızca kalan paketler için yeni iş açar.

## Ön izleme (dry-run) ve onay

Sunucu sayfasından başlatılan güncelleme önce paket yöneticisinin simülasyon kipinde çalışır (APT, DNF, YUM, Zypper). Güncellenecek, kurulacak, kaldırılacak ve sürümü düşecek paketler, indirme boyutu ve yeniden başlatma ihtiyacı gösterilir; güncelleme **onaydan sonra** başlar.

## Güncellenmeyecek paketler

Tüm sunucular, bir grup veya tek bir sunucu için `kernel*`, `mysql-*`, `KB5034439` gibi desenler. Bu paketler panelden, zamanlamalardan ve API'den gelen tüm işlerde atlanır.

## Zamanlanmış güncellemeler

"Her pazar 03:00'te Web grubunda güvenlik güncellemeleri, bakım penceresi 2 saat" gibi kurallar. Ajan pencere içinde bağlanmazsa iş çalışmaz ve *süresi doldu* olarak işaretlenir. İsteğe bağlı olarak, gerekiyorsa sunucu pencere içinde yeniden başlatılır.

**Her bakım penceresi için onay iste** seçiliyse pencere kendiliğinden başlamaz: bir operatör pencereyi önceden veya açıkken **Pencereyi onayla** ile onaylar. Pencere onaysız açıldığında bildirim gönderilir; onay almadan biten pencere atlanır ve denetim kaydına yazılır. Zamanlama değiştirilirse onay geri alınır.

![Zamanlanmış güncelleme](https://raw.githubusercontent.com/alptekinsunnetci/netio.patchman/main/docs/images/schedule.png)

## Kademeli güncellemeler

Çok sayıda sunucuya aşama aşama güncelleme:

- **Canary:** Önce az sayıda sunucu; istenirse canary bitince onay beklenir.
- **Aşamalar:** Eşit büyüklükte aşamalar ya da grup sırasına göre (her grup bir aşama).
- **Güvenlik sınırları:** Eşzamanlı iş sınırı, aşamalar arası bekleme, en yüksek hata oranı. Oran aşılırsa dağıtım kendiliğinden durur.
- Duraklatma, devam ettirme ve iptal elle yapılır ve denetim kayıtlarına yazılır.

## Sağlık kontrolleri ile güvenli güncelleme

Tanımlı ek kontroller (HTTP, TCP, servis, yerel betik) güncellemeden önce ve sonra çalışır. Önceden başarısız kontrolde güncelleme yapılmaz; sonradan bozulan kontrol işi başarısız sayar. Bkz. [[Kaynak İzleme ve Sağlık Kontrolleri|Kaynak-Izleme-ve-Saglik-Kontrolleri]].

## Geri dönüş (rollback)

Snapshot gerektirmez. Her işten önceki ve sonraki paket sürümleri saklanır. **Geri alınabilirliği kontrol et** hiçbir şeyi değiştirmeden eski sürümlerin depoda olup olmadığına bakar; **Onayla ve geri al** paket yöneticisiyle eski sürüme döner ve sonucu paket paket doğrular. Geri dönmeyen paketler başarı gibi gösterilmez. Alpine (apk) ve Windows Update desteklenmez.

## Windows

Windows Update'te bekleyen güncellemeler (KB numarası, başlık, Microsoft önem derecesi) listelenir; güvenlik güncellemeleri, tümü veya seçili KB'ler kurulur. winget kurulu sunucularda üçüncü taraf programlar da güncellenir.
