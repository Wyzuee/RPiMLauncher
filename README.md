# RπM Launcher

**GTA VI için performans odaklı, tek dosyada her şey: profiller, modlar, kayıtlar, kurulum ve güncelleme.**

<p align="center">

[![⬇ İndir — RPM Launcher v0.1.2](https://img.shields.io/badge/%E2%AC%87%EF%B8%8F%20RPM%20Launcher%20v0.1.2%20%C4%B0ND%C4%B0R-ff4d2e?style=for-the-badge&logo=windows11&logoColor=white&labelColor=151c2b)](../../releases/latest/download/RPM-Launcher-Setup-0.1.2.exe)

[![Sürüm](https://img.shields.io/badge/s%C3%BCr%C3%BCm-0.1.2-ff4d2e?style=flat-square)](../../releases)
[![Platform](https://img.shields.io/badge/Windows%2010%2F11%20x64-1d2533?style=flat-square)](#)
[![Boyut](https://img.shields.io/badge/%7E781%20MB-1d2533?style=flat-square)](#)
[![Dil](https://img.shields.io/badge/T%C3%BCrk%C3%A7e%20%2F%20English-37d67a?style=flat-square)](#)

</p>

Windows 10/11 · 64-bit · tek kurulum dosyası (`RPM-Launcher-Setup-0.1.2.exe`)

---

## Kurulum rehberi

1. Yukarıdaki **İndir** düğmesine bas, `RPM-Launcher-Setup-0.1.2.exe` iner.
2. Kurulumu çalıştır. Oyun klasörünü sorar; GTA VI yoksa boş geçebilirsin.
3. Launcher açılınca **kurulum sihirbazı** her şeyi kendisi yapar:
   - GTA VI klasörünü bulur,
   - eksik bileşenleri kurar (Visual C++, DirectX),
   - önerilen profili uygular,
   - eski kayıtlarını içe aktarmayı önerir,
   - Türkçe altyazıyı ve shader hazırlığını %100'e getirir.
4. **Başlat ▶** — oyun açılır.

> Bir adım atlanırsa sorun değil: **Başlat** eksik olan shader hazırlığını kendisi çalıştırır ve bitince oyunu açar.

---

## Öne çıkanlar

- **Profil merdiveni** — Kalite · 60, Dengeli · 60, GTA V Tarzı · 60, Önerilen · 90, Performans · 90, Akıcı · 60 (gerçek), Yüksek FPS · 120.
- **Her profilin kendi kaydı** — oyuncu seçim ekranı, oyun kolu / klavye / fare ile.
- **Modlar** — OpenSix araç paketleri, gta6-mods.fr listesi, Türkçe altyazı.
- **Oyun içi F9/F10 overlay** — π rozeti, sürüm ve launcher renkleri.
- **Tek tık "Kur"** — GTA VI partları indirilir, açılır, setup'ı sessizce kurulur. **Duraklat / İptal / % ilerleme**.
- **Otomatik güncelleme** — GitHub'daki son sürümü denetler, setup'ı indirip kurar.

---

## Profiller

| Profil | Hedef | Özet |
|---|---|---|
| **Kalite · 60** | 60 FPS | En iyi görüntü, yüksek sahne kalitesi |
| **Dengeli · 60** | 60 FPS | Dengeli upscaler ve sahne yükü |
| **GTA V Tarzı · 60** | 60 FPS | 2K çıkış + DLSS Quality, net görüntü |
| **Önerilen · 90** | 90 FPS | 1080p sınıfı + Ultra Quality, FG 3× |
| **Performans · 90** | 90 FPS | Orta sahne yükü, FG 3× |
| **Akıcı · 60 (gerçek)** | 60 FPS | Gerçek 60 FPS: DLSS Performance, düşük yük |
| **Yüksek FPS · 120** | 120 FPS | Hafif sahne, FG 4× |

Profiller VRAM sınıfına ve monitöre göre kendini ayarlar (4K → 2K → 1080p → 720p → 480p).

---

## Ekran görüntüleri

Depodaki [`screenshots`](screenshots) klasörüne bak.

---

## Lisans

**Business Source License 1.1 (BSL 1.1)** — ayrıntılar [`LICENSE`](LICENSE).

- Kişisel, ticari olmayan kullanım ücretsizdir.
- Ticari kullanım, yeniden dağıtım ve **tersine mühendislik / lisans kontrolünü atlatma yasaktır**.
- Değişim tarihi 2030-01-01, değişim lisansı GPL-3.0-or-later.

GTA VI ve ilgili ticari markalar sahiplerine aittir. Bu proje kişisel bir hobi çalışmasıdır.
