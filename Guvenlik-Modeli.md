# Güvenlik Modeli

## Ajan

- Ajan port açmaz; merkezi sunucuya HTTPS ile bağlanır.
- İşler sabit paket yöneticisi komutlarıyla, kabuk (shell) kullanılmadan çalıştırılır; paket adları hem sunucuda hem ajanda doğrulanır.
- Panel ajana komut satırı gönderemez. Özel kontroller yalnızca sunucunun yöneticisinin `health.d` dizinine koyduğu, root'a ait betiklerdir.
- `PATCHMAN_REMOTE_UPDATES=false` ile bir sunucu yalnızca envanter gönderir, iş çalıştırmaz.
- Ajan kendini güncellerken indirilen dosyanın SHA-256 özetini doğrular ve önceki sürümü saklar.

## Sunucu

- Oturum anahtarları, kayıt anahtarları, ajan sırları ve API anahtarları yalnızca SHA-256 özetiyle saklanır.
- Her form gönderimi CSRF anahtarı ve Origin/Referer denetiminden geçer; içerik güvenlik politikası (CSP) satır içi betikleri engeller.
- Roller: **Yönetici** > **Operatör** > **İzleyici**. Operatör ve izleyiciler belirli gruplarla sınırlandırılabilir.
- İki adımlı doğrulama (TOTP) ve tek kullanımlık kurtarma kodları; yönetici tüm kullanıcılar için zorunlu kılabilir.
- Hatalı giriş ve hatalı API anahtarı denemeleri IP bazında sınırlandırılır.
- Kritik işlemler denetim kayıtlarına kullanıcı ve IP adresiyle yazılır.

## Veri

- Veritabanı parolası ilk kurulumda rastgele üretilir ve dışarıya port açılmaz.
- Gizli bilgiler (SMTP parolası, kanal anahtarları) panelde tam olarak gösterilmez, hata mesajlarından çıkarılır.
- Yalnızca güvenlik verisi kaynaklarına (OSV.dev, CISA, FIRST, Microsoft, endoflife.date) ve isteğe bağlı sürüm denetimine çıkış yapılır; hepsi kapatılabilir.
