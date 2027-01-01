# RπM Launcher v0.1.1

İkinci sürüm. Kurulumu kolaylaştıran ve launcher'ı sağlamlaştıran düzeltmeler.

## Yenilikler

- **Kurulum sihirbazı: eski kayıtlarını aktar.** Sihirbaz bu bilgisayardaki GTA VI kayıtlarını tarar; tek tıkla içe aktarılır, mevcut kayıt yedeklenir.
- **Kayıt aktarımı artık sihirbazda.** Kayıtlar sekmesine gitmeye gerek yok.

- **KVKK penceresi.** "Kur"a basınca KVKK Aydınlatma Metni ve Açık Rıza penceresi açılır; onay kutusu işaretlenmeden devam edilmez.
- **Duraklat / Devam et / İptal + ilerleme.** GTA VI indirme-kurulum sırasında `⏸ Duraklat`, `İptal` ve yüzdelik ilerleme çubuğu var (part bazında ve toplam).

- **Lisans altyapısı.** Ayarlar ▸ Lisans kartı: mevcut sürüm (Ücretsiz) ve Pro planı, fiyat tablosu, anahtar etkinleştirme. Pro için satın alma bağlantısı sonradan eklenebilir.
- **BSL 1.1 lisansı.** Depoya `LICENSE` eklendi (kişisel kullanım serbest; ticari kullanım ve tersine mühendislik yasak).
- **Sağlamlaştırılmış derleme.** Semboller kaldırıldı (`strip`), LTO ve boyut optimizasyonu ile binary daha zor incelenir.

## Düzeltmeler

- **Başlat oyunu açmıyordu.** Oyun klasörü artık sürücülerde otomatik aranır; shader hazırlığı eksikse Başlat önce onu çalıştırır ve bitince oyunu açar. Hata olursa ekranda pencere çıkar.
- **Kapatınca tekrar açılmıyordu.** Pencere kapatılınca gizli pencereler kapatılır ve uygulama tamamen çıkar.
- **Güncelleme denetimi hatası.** PowerShell yerine `curl.exe` + JSON ile denetlenir; GitHub bağlantısı sabit (`Wyzuee/RPiMLauncher`).
- **Setup Visual C++ kurar.** `vc_redist.x64.exe` pakete dahil; kurulu değilse sessizce kurulur.
- **Türkçe dublaj kaldırıldı.** Altyazı paketi duruyor.

## Kurulum

`RPM-Launcher-Setup-0.1.1.exe` dosyasını indirip çalıştırın (~781 MB). Setup sihirbazında oyun klasörünü seçin.
