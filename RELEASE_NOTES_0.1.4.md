# RπM Launcher v0.1.4

Online için Wispbyte hesap sistemi.

## Yenilikler

- **Online sekmesi artık "Oyun"un hemen yanında.**
- **Wispbyte hesabı.** Online oynamak ve kayıtları buluta yedeklemek için hesap oluştur / giriş yap. Aydınlatma metni kayıt formunda, onay kutusu zorunlu.
- **Her PC'de tek hesap.** Hesap cihaz kimliğine bağlanır; aynı bilgisayarda ikinci hesap açılamaz.
- **Şifreler SHA-256 (salt + 2000 tur) ile saklanır**, açık şifre tutulmaz.
- **Bulut kayıt yedeği.** "Kayıtlarımı Buluta Kaydet (Wispbyte)" yerel kayıtları yedekler; sunucu erişilebilirse Wispbyte API'sine yükler, değilse yerel kopyada bekletir.
- **Yönetici paneli.** Yönetici kodu ile hesabını yükselt; oyuncu listesi, askıya al / kaldır, yönetici yap / al.
- **Oynamak için hesap zorunlu.** Giriş yapmadan sunucuya bağlanılamaz / oda oluşturulamaz (Pro lisans kapısı ayrıca devam eder).
- **API adresi** `online\relay.json` içindeki `api_base` alanıyla Wispbyte sunucuna yönlendirilebilir (varsayılan `https://rpm-online.wispbyte.com`).

## Kurulum

`RPM-Launcher-Setup-0.1.4.exe` dosyasını indirip çalıştırın.
