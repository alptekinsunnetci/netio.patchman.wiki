# Güvenlik Modeli

🇹🇷 **Türkçe** · 🇬🇧 [[English|Security-Model]]

Bu sayfa kısa bir özettir. Bileşenler, veri akışları, güven sınırları, tehdit modeli ve sıkılaştırma listesi için: **[Mimari ve güvenlik modeli](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/mimari-ve-guvenlik.md)** · [English](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/architecture-and-security.md)

## Ajan

- Ajan port açmaz; merkezi sunucuya HTTPS ile bağlanır.
- İşler sabit paket yöneticisi komutlarıyla, kabuk (shell) kullanılmadan çalıştırılır; paket adları hem sunucuda hem ajanda doğrulanır.
- Panel ajana komut satırı gönderemez. Özel kontroller yalnızca sunucunun yöneticisinin `health.d` dizinine koyduğu, root'a ait betiklerdir.
- `PATCHMAN_REMOTE_UPDATES=false` ile bir sunucu yalnızca envanter gönderir, iş çalıştırmaz.
- Ajan kendini güncellerken indirilen dosyanın SHA-256 özetini doğrular ve önceki sürümü saklar.
- [İmzalı ajan güncellemelerinde](Ajan-Kurulumu#i̇mzalı-ajan-güncellemeleri) ajanlar yalnızca sunucu dışında tutulan bir
  anahtarla imzalanmış sürümleri kurar; ele geçirilen bir sunucu bile onlara kendi dosyasını dağıtamaz.

## Sunucu

- Oturum anahtarları, kayıt anahtarları, ajan sırları ve API anahtarları yalnızca SHA-256 özetiyle saklanır.
- Her form gönderimi CSRF anahtarı ve Origin/Referer denetiminden geçer; içerik güvenlik politikası (CSP) satır içi betikleri engeller.
- Roller: **Yönetici** > **Operatör** > **İzleyici**. Operatör ve izleyiciler belirli gruplarla sınırlandırılabilir.
- Doğrulama uygulaması (TOTP) veya geçiş anahtarlarıyla (WebAuthn: telefon, FIDO2 güvenlik anahtarı, parmak izi veya yüz tanıma) iki adımlı doğrulama ve tek kullanımlık kurtarma kodları; yönetici tüm kullanıcılar için zorunlu kılabilir.
- Tek oturum açma: PKCE, state ve nonce ile OpenID Connect yetkilendirme kodu akışı; kimlik belirtecinin imzası, yayıncısı, hedef kitlesi ve geçerlilik süresi denetlenir. LDAP/Active Directory yalnızca LDAPS veya StartTLS ile (yerel makine dışında). Dizin grupları rolleri ve sunucu gruplarını belirleyebilir; yerel yönetici hesabı her zaman çalışır, `reset-password` herhangi bir hesabı yeniden yerel hesaba çevirir. Yerel bir hesap, sağlayıcı girişiyle asla devralınmaz.
- Hatalı giriş ve hatalı API anahtarı denemeleri IP bazında sınırlandırılır.
- Kritik işlemler denetim kayıtlarına kullanıcı ve IP adresiyle yazılır.

## Veri

- Veritabanı parolası ilk kurulumda rastgele üretilir ve dışarıya port açılmaz.
- Gizli bilgiler (SMTP parolası, kanal anahtarları) panelde tam olarak gösterilmez, hata mesajlarından çıkarılır.
- Yalnızca güvenlik verisi kaynaklarına (OSV.dev, CISA, FIRST, Microsoft, endoflife.date) ve isteğe bağlı sürüm denetimine çıkış yapılır; hepsi kapatılabilir.

## Güvenlik açığı bildirimi

Bir güvenlik açığı bulduysanız herkese açık bir konu (issue) açmayın; GitHub üzerinden özel olarak bildirin: [Report a vulnerability](https://github.com/alptekinsunnetci/netio.patchman/security/advisories/new). Desteklenen sürümler, kapsam ve süreç: [güvenlik politikası](https://github.com/alptekinsunnetci/netio.patchman/blob/main/SECURITY.md#türkçe-özet).
