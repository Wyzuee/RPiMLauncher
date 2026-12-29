# RπM Launcher v0.1.0 — beta

İlk beta sürümü. GTA VI için performans odaklı, her şeyi tek yerde toplayan Türkçe launcher.

## Yenilikler

- **Optimize çalıştırıcı `rpim.exe`**: Oyun artık `vodka.exe` yerine RπM'e özel `rpim.exe` ile başlar. Çalıştırma anında: 1 ms zamanlayıcı, runtime'ya **Yüksek** CPU önceliği, yüksek performanslı GPU tercihi, GameDVR kapalı, Oyun Modu açık — **render kalitesi düşürülmeden** daha kararlı yükleme.
- **Tek tıkla GTA VI kurulumu**: Parçalar `part1.rar`…`part5.rar` (CYBERLEEK 1.0.2.1, Xbox) olarak listelenir; eski uzun adlar da tanınıp yeniden adlandırılır. Yerleşik **7-Zip** ile çıkarılır, arşiv içindeki setup (`setup.exe` / `install.exe` / `*.msi`) bulunup başlatılır ve oyun klasörü otomatik kaydedilir. Toplam ~224 GB için boş sürücü uyarısı (D:).
- **Yeni profil merdiveni** (4K → 2K → 1080p → 720p → 480p): VRAM sınıfı (4/6/8/12 GB) ve monitör çözünürlüğüne göre gerçekten değişen çıktı ve iç render çözünürlüğü; yüksek FPS profilleri çözünürlük/kaliteyi de düşürür. Otomatik → Kalite; kare hedefi 30, kare temposu açık.
- **Basit / Gelişmiş ayarlar**: Basit görünümde yalnızca çözünürlük, kare üretimi (FG), DLSS seçici + modu, hareket bulanıklığı. Tek sabit **"Uygula ve Kaydet"** — siz basmadan diske yazılmaz.
- **İlk kurulum sihirbazı**: GPU adı/VRAM'ine göre önerilen profil (★) tek tıkla uygulanır.
- **Kayıt dosyası penceresi**: "Tara" düğmesi bulunan GTA VI kayıtlarını modal pencerede listeler; içe/dışa aktar.
- **Optimizasyon paketleri** artık gerçek profil uygular (Kaliteyi Koru / Dengeli Kazanç / 4 GB Dostu).
- **gta6-mods.fr (TR)** mod listesi ve "İndir & Kur".
- **OBS bağımlılığı kaldırıldı.**
- **Oyun içi F9/F10 overlay**: RπM logosu (π rozeti), RPiM marka metinleri, **sürüm 0.1.0** (hem F9 panel başlığı hem F10 ayarlar menüsü) ve launcher tema renkleri. F9 paneli Kapalı/Basit/Tam döngüsü, F10 ayarlar menüsü.
- **Yeni profil "Onerilen · 90"**: oyun ici test serisinin (Kalite / Dengeli / Performans / Yuksek FPS + ayarli varyantlar; RTX 5060 8 GB, 2560x1440) kazanani. 1080p sinifi cikis + DLSS Ultra Quality (~832p) ic render, doku detayi 1 kademe dusuk, FG 3x = 90 FPS. 45 sn'lik olcumde 29.7/29.4 FPS taban, ms max ~41, VRAM ~6.4 GB (~0.8 GB bosluk). **Otomatik** artik 8 GB ve alti kartlarda bu profili secer.
- Ayarlar dosyası paylaşımı yok — tek uygulama = tek `settings.ini`; elle ayar değişince profil otomatik **Özel**'e geçer.
- GitHub deposu gömülü: **Wyzuee/RPiMLauncher**; otomatik güncelleme yalnızca setup EXE indirir.

## Kurulum

`RPM-Launcher-Setup-0.1.0.exe` dosyasını indirip çalıştırın (~730 MB, yerleşik runtime + 7-Zip dahil). Setup sihirbazında oyun klasörünü seçin.

## Bilinen sınırlar

- gofile.io bağlantıları bazı ağlardan erişilemiyor; launcher parça linklerini tarayıcıda açar.
- gta6-mods.fr doğrudan arşiv indirmesi ücretsiz hesap girişi ister; bu durumda mod sayfası tarayıcıda açılır.
- Türkçe dublaj paketi henüz dahil değil (altyazı paketi hazır).
- Yönetici isteyen bekleyen RAM/VRAM temizliği ve önbellek eşikleri sonraki sürümde.
