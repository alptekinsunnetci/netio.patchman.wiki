# Sık Sorulan Sorular

🇹🇷 **Türkçe** · 🇬🇧 [[English|FAQ]]

**Yönetilen sunucularda port açmam gerekiyor mu?**
Hayır. Ajan merkezi sunucuya kendisi bağlanır; yalnızca ajanın merkezi sunucuya HTTPS ile erişebilmesi yeterlidir.

**Kaç sunucu yönetilebilir?**
Yüzlerce sunucu için tasarlanmıştır. 100 sunucuya kadar 1 çekirdek, 1 GB bellek ve 5 GB disk önerilir.

**Güncellemeler kendiliğinden kurulur mu?**
Hayır. Güncellemeler yalnızca panelden, zamanlanmış bir kuraldan veya API'den başlatıldığında kurulur. Zamanlanmış güncellemeler, açıkça seçilmedikçe sunucuyu yeniden başlatmaz.

**İnternet erişimi olmayan bir ortamda çalışır mı?**
Evet. Ajanlar çevrimdışı kurulabilir; çevrimdışı modda (1.3.0 ve sonrası) sunucu, başka bir makinede indirilip kopyalanan OSV arşivleri, KEV kataloğu ve EPSS verisiyle eşleştirme yapar; veri kaynakları iç ağdaki yansılara da yönlendirilebilir. Panel dış kaynak (CDN, yazı tipi) kullanmaz. Bkz. kurulum kılavuzu 8. bölüm.

**Windows sunucular destekleniyor mu?**
Evet: Windows Server 2016-2025 ve Windows 10/11. Windows Update güncellemeleri, KB'lerin düzelttiği CVE'ler, kurulu programlar, winget güncellemeleri ve kaynak izleme desteklenir.

**Güvenlik açığı verisi nereden gelir?**
OSV.dev (dağıtımların resmî güvenlik duyuruları ve CVE kayıtları), CISA KEV, FIRST EPSS ve Microsoft Security Update Guide. Açıklamalar çevrilmeden, kaynağındaki haliyle gösterilir.

**Hangi veritabanı kullanılır?**
Varsayılan olarak Compose'daki PostgreSQL 17. İsterseniz SQLite veya dış bir PostgreSQL kullanabilirsiniz.

**Arayüz hangi dillerde?**
Türkçe, İngilizce, Almanca ve Rusça. Her kullanıcı kendi dilini seçer.

**Kullanıcılar Active Directory veya tek oturum açma ile giriş yapabilir mi?**
Evet: OpenID Connect (Keycloak, Microsoft Entra ID, Okta, Authentik…) ve LDAP/Active Directory, **Sistem Ayarları → Oturum açma** sayfasında kurulur. Dizin grupları rolü ve görünen sunucu gruplarını belirleyebilir. Yerel hesaplar çalışmaya devam eder.

**Lisansı nedir?**
Apache License 2.0 + Commons Clause: kullanabilir, değiştirebilir ve dağıtabilirsiniz, ancak yazılımı veya ona dayalı bir hizmeti satamazsınız. Ayrıntılar depodaki LICENSE dosyasında.
