# RπM Launcher v0.1.2

Kullanım kolaylığı ve deneyim güncellemesi.

## Yenilikler

- **"Kur" artık torrent ile indiriyor.** Part part indirme sistemi kaldırıldı; `GTA6.Xbox.v1.0.2.1-CYBERLEEK` torrent dosyası **launcher'ın içine gömüldü**. **Kur**'a bas: oyun tek seferde indirilir (gömülü BitTorrent motoru: tracker + DHT, parça doğrulamalı, kaldığı yerden devam eder, duraklat/iptal), bitince oyun klasörü otomatik seçilir. ~224 GB boş alan gerekir.
- **Kurulum sihirbazı oyunu tarar.** GTA VI bu bilgisayarda kurulu değilse sihirbaz bunu söyler ve **"Torrent ile GTA VI kur"** düğmesini önerir (gömülü torrent ile kurar).
- **Oyun açıkken launcher'ı yeniden açarsan** "Başlat" butonu anında **"Oyunu Durdur"** olur. Launcher oyunu 4 saniyede bir yoklar.
- **Sistem tepsisi.** Kapatınca pencere sağ alttaki tepsi alanına küçülür (ayar: **Oyun ▸ Kapatınca sistem tepsisine küçült**). Tepsi simgesine sol tıkla pencere geri gelir; sağ tık menüsü: Aç / Çıkış.
- **Modlar artık tarayıcıya gerek yok.** gta6-mods.fr listesinde **Kur** düğmesine basınca launcher dosyayı kendi içinde indirir, açar ve `runtime\mods` klasörüne kurar (site doğrulaması launcher'ın gizli penceresinde çalışır). İstersen **"Kurduktan sonra hemen etkinleştir"** anahtarını kapatıp modu pasif kurarsın.
- **Yeni sürüm bildirimi ve eski sürüm geçersizliği.** Açılışta GitHub'daki son sürüm denetlenir; yeni sürüm varsa üstte şerit çıkar ve güncelleyene kadar **Başlat** kilitli kalır ("Bu sürüm artık geçersiz").
- **KVKK metni her seferinde.** Oyun kurulum kartındaki onay kutusu kaldırıldı; metin **Kur** ya da **Kalanları İndir**e her basışta açılan pencerede görünür (bir kez kabul etmek yetmez).
- **"GTA VI Part 1 … Part 5"** adlandırması listede, ilerleme çubuğunda ve günlükte.
- **Duraklat / İptal** butonları daha belirgin (büyük, renkli).
- **Lisans kartı** şimdilik gizli (altyapı hazır, sonra açılır).

## Düzeltmeler

- **İptal artık çalışıyor.** İndirme sırasında İptal'e basınca zincir durur, açık indirme iptal edilir, yarım dosya silinir.
- Başlat öncesi otomatik shader hazırlığı ve oyun klasörü otomatik bulma.

## Kurulum

`RPM-Launcher-Setup-0.1.2.exe` dosyasını indirip çalıştırın (~780 MB).
