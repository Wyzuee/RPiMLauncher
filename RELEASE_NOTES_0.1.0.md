# RπM Launcher v0.1.0 — İlk Sürüm

İlk sürüm. GTA VI için performans odaklı, her şeyi tek yerde toplayan Türkçe launcher.

## Yenilikler

- **Kurulum sihirbazı her şeyi kendisi yapıyor** — ilk açılıştaki sihirbaz eksik zorunlu bileşenleri (Visual C++ 2015-2022, DirectX) otomatik kurar, önerilen profili uygular, Türkçe altyazıyı kurar ve shader hazırlığını %100’e getirir; **Başlat** öncesi hiçbir şey elle yapılmaz. Setup ayrıca Visual C++ çalışma zamanını kurulu değilse sessizce kurar.
- **Başlat’a basınca oyunun açılmaması düzeltildi** — oyun klasörü/exe’si tüm sürücülerde otomatik aranır (yanlış `game_exe` yolu düzeltilir, alt klasörler taranır); shader hazırlığı %100 değilse **Başlat** önce onu otomatik çalıştırır ve bitince oyunu açar. Başlatılamazsa artık ekranda açık bir hata penceresi çıkar.

- **Türkçe dublaj kaldırıldı** — ilk sürümde dublaj paketi (`winmm.dll`) setup ve launcher’dan çıkarıldı; Türkçe altyazı / menü çevirisi paketi duruyor.

- **GTA V Tarzı · 60 profili** — net görüntü + 60 FPS: 2560×1440 çıkış, DLSS Quality (1708×960 iç render), FG 2×, doku 1 kademe düşük (≤8 GB), gölge orta, yansımalar kapalı, draw %100, kalabalık %65 / trafik %50. Oyun içi: 28.1 FPS taban, min 26, ms 35–38, VRAM ~6.97 GB.
- **Oyuncu profilleri (her profilin kendi kaydı)**: **Başlat**'a basınca tam ekran oyuncu seçim ekranı açılır — gamepad, klavye veya fareyle kullanılır (D-Pad/çubuk: gezin, **A/Enter**: oyna, **Y/N**: yeni profil, **X/Del**: sil, **B/Esc**: iptal). Her profilin kayıtları ayrı klasörde tutulur; seçilen profilin kaydı yüklenir, oyun kapanınca o profile kaydedilir. Aynı cihazı farklı kullanıcılar için kullanabilirsin.
- **Modlar düzeltildi — artık oyuna gerçekten ekleniyor**: OpenSix araç paketleri (ör. 157 gerçek araç: `pack-extras.zip` + `levels.o6tail.part1/part2`) otomatik olarak `game\mods` klasörüne kurulur (`levels.o6tail` birleştirilir, `.o6meta` zaman damgaları eşitlenir, `xinput1_4.dll` rpim.exe yanına konur); `.dll`/`.asi` eklentileri `runtime\mods` içine düz kopyalanır. Aç/kapat anahtarı gerçekten uygular; oyun açıkken mod değişikliği engellenir. Oyun başlarken etkin modlar otomatik uygulanır.
- **Akıllı RAM + VRAM temizliği**: 5 dakikalık sınırsız VRAM geçişi oyunun doku/belleklerini boşaltıp takılmaya yol açıyordu. Artık otomatik geçişte RAM her zaman temizlenir; VRAM'e yalnızca oyun açıkken **boş VRAM ~600 MB'ın altına düşerse kısa trim** uygulanır (aksi halde rapor "atlandı — boş VRAM N MB" yazar). **Şimdi Temizle** her zaman tam trim yapar. Yeni **geçici dosya temizliği** (TEMP, 24 saatten eski dosyalar; kullanımdakiler atlanır) ayrıntılı rapor döner.
- **Optimize çalıştırıcı `rpim.exe`**: Oyun artık `vodka.exe` yerine RπM'e özel `rpim.exe` ile başlar. Çalıştırma anında: 1 ms zamanlayıcı, runtime'ya **Yüksek** CPU önceliği, yüksek performanslı GPU tercihi, GameDVR kapalı, Oyun Modu açık — **render kalitesi düşürülmeden** daha kararlı yükleme.
- **Launcher içinden GTA VI indirme + tek tıkla kurulum**: Kurulum kartında tek bir **kurulum klasörü** seçilir; parçalar `<klasör>\parts`, oyun `<klasör>\game` altına gelir. **KVKK Aydınlatma Metni ve Açık Rıza Metni** onay kutusu işaretlenmeden indirme/kurulum kilitlidir (onay `state.json`'da saklanır, geri alınabilir). "Kalanları İndir" launcher içindeki indirme penceresini açar (gofile.io); `part1.rar`…`part5.rar` doğrudan `parts\partN.rar` olarak kaydedilir, sıradaki eksik part otomatik açılır; "Tarayıcıda Aç" yedek yolu vardır. "Tek Tıkla Kur" yerleşik **7-Zip** ile `game` klasörüne açar, içindeki setup'ı başlatır ve oyun klasörünü otomatik kaydeder. Eski uzun adlar da tanınıp yeniden adlandırılır. Toplam ~224 GB için boş sürücü uyarısı.
- **Yeni profil merdiveni** (4K → 2K → 1080p → 720p → 480p): VRAM sınıfı (4/6/8/12 GB) ve monitör çözünürlüğüne göre gerçekten değişen çıktı ve iç render çözünürlüğü; yüksek FPS profilleri çözünürlük/kaliteyi de düşürür. Otomatik → Kalite; kare hedefi 30, kare temposu açık.
- **Basit / Gelişmiş ayarlar**: Ayarlar sayfasının en üstünde **Kalite ve Ayarlar** kartı (profiller + hızlı seçimler: çözünürlük, FG, DLSS, hareket bulanıklığı) yer alır; Gelişmiş kartlar (optimizasyon, ekstralar, kayıtlar) Basit görünümde gizlenir; tüm ipuçları/belgeler sayfanın en altındaki açılır **Belgeler** kutusundadır. Sekme değiştirince sayfa başa kayar. Tek sabit **"Uygula ve Kaydet"** — siz basmadan diske yazılmaz.
- **İlk kurulum sihirbazı**: GPU adı/VRAM'ine göre önerilen profil (★) tek tıkla uygulanır.
- **Kayıt dosyası penceresi**: "Tara" düğmesi bulunan GTA VI kayıtlarını modal pencerede listeler; içe/dışa aktar.
- **Optimizasyon paketleri** artık gerçek profil uygular (Kaliteyi Koru / Dengeli Kazanç / 4 GB Dostu).
- **gta6-mods.fr (TR)** mod listesi ve "İndir & Kur".
- **OBS bağımlılığı kaldırıldı.**
- **Oyun içi F9/F10 overlay**: RπM logosu (π rozeti), RPiM marka metinleri, **sürüm 0.1.0** (hem F9 panel başlığı hem F10 ayarlar menüsü) ve launcher tema renkleri. F9 paneli Kapalı/Basit/Tam döngüsü, F10 ayarlar menüsü.
- **Yeni profil "Önerilen · 90"**: oyun içi test serisinin (Kalite / Dengeli / Performans / Yüksek FPS + ayarlı varyantlar; RTX 5060 8 GB, 2560×1440) kazananı. 1080p sınıfı çıkış + DLSS Ultra Quality (~832p) iç render, doku detayı 1 kademe düşük, FG 3× = 90 FPS. 45 sn oyun içi ölçüm: **ort. 30.0 FPS, min 29, ms max 34, VRAM ~6.85 GB, boş RAM ~950 MB, tek takılma yok**. **Otomatik** artık 8 GB ve altı kartlarda bu profili seçer.

- **Yeni profil "Akıcı · 60 (gerçek)"**: gerçek (FG öncesi) 60 FPS hedefi — 1080p çıkış, DLSS Performance (~540p iç render), FG 2×, kalabalık %50, trafik %25, çizim %70, gölge düşük, yumuşak gölge/çim gölgesi kapalı. Klasik profillerin "30 gerçek × FG" tabanından farklı olarak kare hızı sınırı 60; oyun içi ölçümde gösterilen 60–120 FPS kare üretimiyle gelirken girdi tepkisi gerçek kare hızındadır (RTXMFG: realFps 19.9 → 4× FG ~80). Ayrıca 16 GB tek kanal RAM (tek çubuk) tespiti en etkili donanım iyileştirmesi olarak kullanıcıya bildirilir.- Ayarlar dosyası paylaşımı yok — tek uygulama = tek `settings.ini`; elle ayar değişince profil otomatik **Özel**'e geçer.

- **Çökme düzeltmesi (`Modları Getir`)**: gta6-mods.fr sayfası Türkçe karakter içerdiğinden 12000 baytlık blok kesimi UTF-8 karakter ortasına denk gelip uygulamayı çökertiyordu (`fetch_gta6mods`, `0xc0000409`). `floor_char_boundary` ile kesim güvenli hale getirildi.
- **"Kur" artık her şeyi kendi yapıyor**: `game_install_auto` — eksik partlar launcher içindeki indirme penceresinde sırayla indirilir (gofile "Download" düğmesine otomatik basar, başarısız partı 3 kez yeniden dener), tüm partlar inince otomatik olarak 7-Zip ile açılır, arşivdeki setup (Inno Setup / NSIS / 7-Zip SFX / MSI / WinRAR SFX) sessiz bayraklarla hedef klasöre kurulur, bulunamazsa görünür kuruluma düşer ve oyun klasörü otomatik seçilir. Mod tarafında gta6-mods.fr hesap girişi isterse mod sayfası tarayıcıda açılır; launcher İndirilenler klasörünü izler ve indirilen zip/rar/7z dosyasını otomatik kurup oyuna uygular (`mods-changed` olayı).
- **Gece parlaklığı**: tüm profiller `gamma = 17` yazar (oyun varsayılanı 15 = gamma 2.4; 17 ≈ 2.51 → akşam sahneleri bir tık daha aydınlık). Ayarlar → Kalite ve Ayarlar → hızlı seçimlerde "Parlaklık (gece)" 15–20 arası değiştirilebilir.- GitHub deposu gömülü: **Wyzuee/RPiMLauncher**; otomatik güncelleme yalnızca setup EXE indirir.

## Kurulum

`RPM-Launcher-Setup-0.1.0.exe` dosyasını indirip çalıştırın (~755 MB, yerleşik runtime + 7-Zip dahil). Setup sihirbazında oyun klasörünü seçin.

## Bilinen sınırlar

- gofile.io bağlantıları bazı ağlardan erişilemiyor; launcher içi indirme çalışmazsa "Tarayıcıda Aç" yedek yolu ve `parts` klasörüne elle koyma desteklenir. KVKK onayı zorunludur.
- gta6-mods.fr doğrudan arşiv indirmesi ücretsiz hesap girişi ister; bu durumda mod sayfası tarayıcıda açılır.
- **Sistem ipucu:** Windows sayfa dosyası (pagefile) HDD'deyse oyunun 17–19 GB bellek ihtiyacı yüzünden 3–10 sn'lik takılmalar olur — sayfa dosyasını NVMe/SSD'de tutun (16–32 GB).
- Yönetici isteyen bekleyen RAM/VRAM temizliği ve önbellek eşikleri sonraki sürümde.
