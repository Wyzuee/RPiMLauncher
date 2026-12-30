# RπM Launcher

**GTA VI için performans odaklı, her şeyi tek yerde toplayan Türkçe launcher — v0.1.0 (beta).**

[![Sürüm](https://img.shields.io/badge/s%C3%BCr%C3%BCm-0.1.0--beta-ff4d2e)](../../releases)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-1d2533)](../../releases)
[![Dil](https://img.shields.io/badge/dil-T%C3%BCrk%C3%A7e%20%2F%20English-37d67a)](#dil--language)

## Öne çıkanlar

- **GTA V Tarzı · 60 profili** — en net görüntü + akıcı 60 FPS: **2560×1440 çıkış** + **DLSS Quality** (1708×960 iç render) + **FG 2×**, doku 1 kademe düşük (≤8 GB VRAM), gölge orta, yansımalar kapalı, draw %100, DOF / vignette / heat haze açık, kalabalık %65 / trafik %50. Oyun içi ölçüm (RTX 5060 8 GB): 28.1 FPS taban, min 26, ms 35–38, VRAM ~6.97 GB.
- **Türkçe dublaj modu gerçekten uygulanıyor** — Modlar ▸ Türkçe Dublaj slotuna konan `winmm.dll` gibi kancalar oyun klasörüne kopyalanır (önceki dosya yedeklenir), kapatınca geri alınır, oyun açılırken otomatik uygulanır. Slot (`runtime\mods\tr_dublaj\winmm.dll` + `dublaj.json`) **setup kurulumuna dahildir**; Defender'ın karantinaya aldığı kopya geri yüklendi ve `C:\App\RπM` ile oyun klasörü Defender istisnalarına eklendi. *Not: Prolog Türkçe Dublaj demosunun `winmm.dll`'i Windows Defender tarafından `Trojan:Win32/Wacatac.B!ml` (ML sezgisel) işaretlenmişti; dosya topluluk yapımı bir dublaj kancasıdır.*
- **Tek tık "Kur" (oyun + mod)**: oyun kurulumunda Kur düğmesi eksik partları launcher içinde sırayla (part1 → part5) indirir, hepsi inince 7-Zip ile açar, arşivdeki setup'ı sessizce (Inno/NSIS/7z-SFX/MSI) çalıştırır ve oyun klasörünü otomatik seçer. gta6-mods.fr modlarında giriş istenirse mod sayfası açılır ve indirilen arşiv İndirilenler klasörüne düştüğü anda launcher onu otomatik kurup oyuna uygular.
- **Oyuncu profilleri — her profilin kendi oyun kaydı**: **Başlat**'a basınca tam ekran bir **oyuncu seçim ekranı** açılır. Gamepad (D-Pad / sol çubuk: gezin, **A**: oyna, **Y**: yeni profil, **X**: sil, **B**: iptal), klavye (yön tuşları, Enter, N, Del, Esc) ve fare ile kullanılır. Her profilin kayıtları `profiles\<id>\saves` altında ayrı tutulur; seçilen profilin kaydı oyuna yüklenir, oyun kapanınca son durum o profile geri yazılır. Aynı cihazı paylaşan farklı oyuncular birbirinin kaydını görmez.
- **Modlar artık gerçekten uygulanıyor**: OpenSix araç paketleri (`pack-extras.zip` + `levels.o6tail.part1/part2`, ör. 157 gerçek araç) `game\mods` klasörüne kurulur (+ `levels.o6tail` parçalarından birleştirilir, `.o6meta` zaman damgaları yerel RPF'lere eşitlenir, `xinput1_4.dll` rpim.exe yanına konur); `.dll`/`.asi` eklentileri `runtime\mods` klasörüne düz kopyalanır. Aç/kapat anahtarı gerçekten uygular/kaldırır, oyun açıkken mod değişikliği engellenir. Modlar oyun başlarken otomatik uygulanır.
- **Yerleşik RπM Runtime — optimize çalıştırıcı `rpim.exe`** (vodka tabanlı) — oyun artık `vodka.exe` yerine RπM'e özel `rpim.exe` ile başlatılır. Çalıştırma anında zararsız işletim sistemi optimizasyonları uygulanır: 1 ms zamanlayıcı çözünürlüğü, runtime'ya **Yüksek** CPU önceliği, oyuna **yüksek performanslı GPU** tercihi, GameDVR kapalı, Oyun Modu açık, tam ekran pencere iyileştirmeleri — **render kalitesi düşürülmeden** daha kararlı yükleme.
- **DLSS / DLSS RR / DLSS INT8 / FSR / XeSS / Streamline / MFG-Unlocker** bileşenleri tek tıkla kurulur (GPU'ya göre otomatik seçim).
- **Akıllı profil merdiveni** — donanım (GPU adı, VRAM) + monitör çözünürlüğü otomatik algılanır; çıkış merdiveni: **4K → 2K → 1080p → 720p → 480p**.
- **Basit ve Gelişmiş ayarlar** — Ayarlar sayfasının en üstünde **Kalite ve Ayarlar** kartı (profiller + hızlı seçimler) yer alır; Gelişmiş kartlar (optimizasyon, ekstralar, kayıtlar) Basit görünümde gizlenir, tüm ipuçları/belgeler sayfanın en altındaki açılır **Belgeler** kutusundadır. Sekme değiştirince sayfa başa kayar. Tek sabit **"Uygula ve Kaydet"** düğmesi; siz basmadan hiçbir şey diske yazılmaz.
- **"Özel" (Custom) profil** — herhangi bir ayarı elle değiştirdiğinizde profil otomatik olarak *Özel*'e geçer. Ayar dosyası paylaşılmaz: tek uygulama = tek `settings.ini`.
- **Launcher içinden GTA VI indirme + tek tıkla kurulum** — Kurulum kartında tek bir **kurulum klasörü** seçilir (`<klasör>\parts` + `<klasör>\game`). KVKK Aydınlatma Metni ve Açık Rıza Metni onay kutusu işaretlenmeden indirme/kurulum kilitlidir (onay `state.json`'da saklanır, geri alınabilir). "Kalanları İndir" launcher içindeki indirme penceresini açar (gofile.io); `part1.rar` … `part5.rar` (CYBERLEEK 1.0.2.1, Xbox) doğrudan `<klasör>\parts\partN.rar` olarak kaydedilir, sıradaki eksik part otomatik açılır. "Tek Tıkla Kur" boyutları doğrular, yerleşik **7-Zip** ile `game` klasörüne çıkarır, içindeki setup'ı başlatır ve oyun klasörünü otomatik kaydeder. Eski uzun dosya adları da tanınıp `partN.rar` olarak işlenir.
- **Shader prewarm** — %100 olmadan "Başlat" kilitli kalır; shaderlar bir kez hazırlanır.
- **Optimizasyon paketleri** — *Kaliteyi Koru*, *Dengeli Kazanç*, *4 GB Dostu* (gerçek profil uygular: gölge, çim, yaya/trafik, doku detayı, iç render).
- **Kayıt aktarımı** — "Tara" düğmesi bilgisayardaki tüm GTA VI kayıtlarını modal pencerede listeler; içe/dışa aktar, mevcut kayıt otomatik yedeklenir.
- **gta6-mods.fr (TR) entegrasyonu** — Modlar sekmesinde popüler modlar listelenir, "İndir & Kur" tek tık; site ücretsiz hesap isterse mod sayfası tarayıcıda açılır.
- **Oyun sırasında akıllı RAM + VRAM temizliği** — ilk temizlik 45 sn sonra, sonra seçilen aralıkla (varsayılan 2 dk). Otomatik geçişte RAM her zaman temizlenir; VRAM'e yalnızca **boş VRAM ~600 MB'ın altına düşerse** kısa trim yapılır (aksi halde "atlandı" nedeni raporlanır). **Şimdi Temizle** her zaman tam VRAM trim'i yapar. Ayrıca geçici dosya temizliği (TEMP, 24 saatten eski; kullanımdaki dosyalar atlanır) rapor döner.
- **Oyun içi overlay** — **F9** performans paneli (Kapalı / Basit / Tam), **F10** ayarlar menüsü; RπM logosu (π rozeti), RPiM marka metni, **sürüm 0.1.0** ve launcher teması renkleri ile.
- **Otomatik güncelleme** — bu repodaki en son Release kontrol edilir, sadece setup EXE indirilir. Depo adı uygulamaya gömülüdür (`Wyzuee/RPiMLauncher`).
- **Türkçe arayüz + English**, Türkçe hata mesajları ve komutlar.

## Ekran görüntüleri

| Oyun / Profil | Ayarlar — Basit |
| --- | --- |
| ![Oyun sekmesi](screenshots/01-oyun.png) | ![Ayarlar Basit](screenshots/02-ayarlar.png) |

| Ayarlar — Gelişmiş | Kurulum — GTA VI parçaları |
| --- | --- |
| ![Ayarlar Gelişmiş](screenshots/03-ayarlar-gelismis.png) | ![Kurulum](screenshots/05-kurulum.png) |

| Modlar (gta6-mods.fr) | Kayıt dosyası kartı (Ayarlar) |
| --- | --- |
| ![Modlar](screenshots/04-modlar.png) | ![Kayıtlar](screenshots/06-kayitlar.png) |

| Oyun içi performans paneli (F9) | Oyun içi ayarlar menüsü (F10) |
| --- | --- |
| ![Overlay F9](screenshots/07-overlay-f9.png) | ![Overlay F10](screenshots/08-overlay-f10.png) |

## Çözünürlük / profil merdiveni

| Profil | Amaç | 8 GB / 2K monitör örneği (RTX 5060) |
| --- | --- | --- |
| Otomatik ★ | Donanıma göre en dengeli (≤8 GB → **Önerilen · 90**) | 1920×1080 · iç 1478×832 · Ultra Quality · FG 3× |
| **Önerilen · 90** | **Oyun içi test kazananı** (drop'suz 30 FPS tabanı → 90 FPS) | 1920×1080 · iç 1478×832 · Ultra Quality · doku 1 kademe ↓ · FG 3× |
| Kalite · 60 | Görüntü kalitesi (en yüksek çıkış sınıfı) | 2560×1440 · iç 1708×960 · Kalite · FG 2× |
| Dengeli · 60 | Kalite/performans dengesi | 2560×1440 · iç 1708×960 · Kalite · FG 2× (daha hafif sahne) |
| Performans · 90 | 90 FPS hedefi | 1920×1080 · iç 1478×832 · Ultra Quality · FG 3× |
| Yüksek FPS · 120 | 120 FPS hedefi | 1920×1080 · iç 1280×720 · Kalite · FG 4× |
| **Akıcı · 60 (gerçek)** | **Gerçek (FG öncesi) 60 FPS hedefi** — düşük CPU/VRAM yükü | 1920×1080 · iç 960×540 · Performance · FG 2× · kalabalık %50 · trafik %25 · çizim %70 · gölge düşük |

> **Test notu (RTX 5060 8 GB, 2560×1440, 45 sn oyun içi ölçüm):** Kalite 22.1 FPS ort. (min 4, ms max 240, VRAM 7.07 GB), Dengeli 12.3 FPS (min 0, 10.9 sn takılma), Performans · 90 24.8 FPS (min 2), Yüksek FPS · 120 27.4 FPS (min 8), **Önerilen · 90 = kilitli 30 FPS tabanı (min 29, ms max 34, VRAM ~6.85 GB, boş RAM ~950 MB)**. Yeni profil `optimum` kimliğiyle `profile.rs`'e eklendi; Otomatik, 8 GB ve altı kartlarda onu seçer.
>
> **Ölçüm notu / sistem ipucu:** İlk testlerde aynı profilde bile rastgele 3–10 sn takılmalar görüldü; nedeni Windows sayfa dosyasının (pagefile) 5400 rpm HDD'de olmasıydı (oyun 17–19 GB bellek ayırıyor, RAM 16 GB). Sayfa dosyası NVMe SSD'ye (16–32 GB) taşındıktan sonra aynı profil **45 sn boyunca 44/45 örnekte tam 30 FPS, min 29, ms max 34** ölçüldü. GTA VI oynarken sayfa dosyanızı mutlaka SSD/NVMe'de tutun.
>
> **Gerçek FPS vs kare üretimi (30.12.2026):** Oyun içi ölçümde RTX 5060 8 GB sistemde tüm klasik profiller **gerçek ~20–30 FPS** tabanında kalıyor; tabloda yazan 60/90/120 kare üretimiyle (FG) gösterilen karedir — girdi tepkisi gerçek FPS hızındadır. RTXMFG durum dosyası bunu doğruluyor: `realFpsMilli 19948` (gerçek 19.9 FPS) → 4× FG ile ~80 gösterilen FPS. Bu yüzden **Akıcı · 60 (gerçek)** profili `frame_rate = 60` sınırı, 1080p çıkış + DLSS Performance (~540p) ve hafif sahne yükü ile gerçek kare hızını yükseltmeyi hedefler. Aynı ölçümde sistemin **tek kanal RAM** (16 GB tek çubuk DDR5-4800, 2 slotun biri boş) ile çalıştığı görüldü — bu, CPU darboğazını ve takılmaları ciddi biçimde artırır; ikinci bir aynı hızda çubuk (çift kanal) en etkili donanım iyileştirmesidir.
>
> **Sistem ipucu:** Oyun sırasında RAM temizliği artık VRAM'e dokunmaz (CUDA rezervasyonu oyunun doku/belleklerini boşaltıp araba sürerken takılmaya yol açıyordu; kaldırıldı). Sayfa dosyası (pagefile) HDD'deyse oyunun 17–19 GB'lık bellek ihtiyacı yüzünden 3–10 saniyelik takılmalar olur — Windows sayfa dosyasını NVMe/SSD'de tutun (16–32 GB).

VRAM sınıfı (Otomatik / 4 GB / 6 GB / 8 GB / 12 GB) ve çıkış kalitesi tavanı (4K / 2K / 1080p / 720p / 480p) bu tablonun üstüne **tavan** olarak uygulanır: örneğin **4 GB modu** 2K monitörü düşük çözünürlüğe indirir. Kare hızı hedefi klasik profillerde `30`, Akıcı · 60 (gerçek) profilinde `60` + kare temposu açıktır; Performans 3×, Yüksek FPS 4× FG kullanır.

## Kurulum

1. Sağdaki **Releases** bölümünden `RPM-Launcher-Setup-0.1.0.exe` dosyasını indirin. Yalnızca launcher arayüzünü güncellemek isterseniz `rpm-launcher.exe` dosyasını indirip kurulu `C:\App\RπM\rpm-launcher.exe` üzerine kopyalamanız yeterlidir.
2. Setup'ı çalıştırın; oyun klasörünüzü seçin (launcher içinden **Kurulum → Klasör Seç…** ile sonradan değiştirilebilir).
3. İlk açılışta sihirbaz GPU adı + VRAM'inize göre önerilen profili (★) gösterir; tek tıkla uygulayın.
4. **Kurulum** sekmesinde eksik bileşenler için **Eksikleri Kur** düğmesine basın.
5. Shader prewarm %100 olunca **Başlat** açılır; oyun `rpim.exe` optimize çalıştırıcısı ile başlar.

### GTA VI oyun dosyalarını tek tıkla kurmak

**Kurulum** sekmesindeki "GTA VI Kurulumu" kartında önce **Kurulum klasörü** seçin (parçalar `<klasör>\parts`, oyun `<klasör>\game` altına gelir), ardından **KVKK Aydınlatma Metni ve Açık Rıza Metni**'ni okuyup onay kutusunu işaretleyin. "Kalanları İndir" launcher içindeki indirme penceresinde gofile.io sayfasını açar; `Download` düğmesi (gerekirse otomatik tıklanır) dosyayı doğrudan `parts\partN.rar` olarak kaydeder, sıradaki eksik part otomatik yüklenir. Beş part hazır olunca "Tek Tıkla Kur" boyutları doğrular, `game` klasörüne açar, içindeki setup'ı başlatır ve oyun klasörünü kaydeder. Toplam ~224 GB gerektiğinden boş bir sürücü seçin — disk alanı azsa launcher sizi uyarır.

> Beta notu: v0.1.0 ilk beta sürümüdür. Kurulum paketi yerleşik runtime + 7-Zip + bileşenler dahil ~755 MB'tır.

## Bilinen sınırlar (beta)

- **gofile.io** bağlantıları bazı ağlarda erişilemez; bu durumda "Tarayıcıda Aç" yedek yolu kullanılabilir ve indirilen partları `parts` klasörüne koymanız yeterlidir. KVKK onayı zorunludur; onay geri alınırsa indirme/kurulum kilitlenir.
- **gta6-mods.fr** doğrudan arşiv indirmesi Cloudflare + form girişi ister; "İndir & Kur" giriş gerektiğinde sayfayı tarayıcıda açar ve Türkçe bilgi verir.
- Türkçe dublaj slotu (`winmm.dll`) setup kurulumuna dahildir ve Defender istisnaları eklendi; dublaj paketinin güncel sürümleri Modlar sekmesinden yönetilir. Altyazı paketi ayrıca kurulur.
- Oyun içi F9/F10 overlay'i runtime ikilisindeki marka alanları ve sürüm sabitleri yamalanarak RπM'e uyarlanır (`scripts/patch_overlay_brand.py`).
- Yönetici yetkisi isteyen bekleyen RAM/VRAM temizliği (elevated standby purge) ve önbellek temizleme eşikleri sonraki sürümdedir.

## Dil / Language

Arayüz Türkçe ve İngilizce'dir; sağ üstteki **Türkçe** düğmesiyle değiştirilir. Komutlar ve hata mesajları Türkçe'dir.

## Lisans

Bu proje kişisel bir beta çalışmasıdır; GTA VI ve ilgili ticari markalar sahiplerine aittir.
