# KKTC Cumhurbaşkanlığı Seçim Raporları — 2020 ve 2025

**2020 Raporu:** <https://ryucel.github.io/kktc-cumhurbaskanligi-secim-raporu/>  
**2025 Raporu:** <https://ryucel.github.io/kktc-cumhurbaskanligi-secim-raporu/2025.html>  
**Veri dosyaları:** <https://ryucel.github.io/kktc-cumhurbaskanligi-secim-raporu/veri/>  
**Depo:** <https://github.com/RYucel/kktc-cumhurbaskanligi-secim-raporu>

Kuzey Kıbrıs 2020 ve 2025 Cumhurbaşkanlığı Seçimlerinin sandık, mahalle, ilçe ve bölge düzeyindeki analizini iki ayrı sayfada sunan, çevrimdışı çalışan interaktif raporlar. 2020 sayfası 2020'nin iki turunu ve 2015 → 2020 karşılaştırmasını, 2025 sayfası 2025 tek turunu ve 2020 → 2025 karşılaştırmasını içerir.

## Sitede neler var?

- **2020 Raporu (`index.html`) — 1. tur → 2. tur:** 738 sandık, 238 mahalle, 6 ilçe, 19 bölge ve 248 harita poligonu.
- **2020 Raporu — 2015 → 2020:** 2015 2. tur Akıncı–Eroğlu tablosu ile 2020 2. tur Akıncı–Tatar tablosunun 238 mahallede karşılaştırması.
- **2025 Raporu (`2025.html`) — tek tur ve 2020 → 2025:** 777 sandık, 8 aday; 2020 2. tur Akıncı–Tatar ile 2025 Erhürman–Tatar sonuçlarının 238 mahallede karşılaştırması.
- **İnteraktif harita:** mahalle ve bölge seçimi, mahalle detay paneli, harita üzerinde değer taraması.
- **Analiz görünümleri:** sandık tablosu ve arama, aday oyları, ilçe/bölge dağılımı, katılım–oy payı saçılım grafiği, sıralamalar.
- **Beş yorum bloğu (2020 sayfasında 3, 2025 sayfasında 2):** 2020 1. tur → 2. tur; 2015 R2 → 2020 R2 (Akıncı); 2015 R2 → 2020 R2 (Eroğlu → Tatar/UBP); 2020 R2 → 2025 (Erhürman); 2020 R2 → 2025 (Tatar). Yorumların sahibi: `DeepSeek V4.1 Flash 1214 Free`.
- **Yöntem, QA ve kaynaklar:** hesaplama kuralları, kapsam dışı belgeler, veri kalitesi uyarıları ve 20 doğrulama kontrolü.

Her rapor tek dosyalık bir HTML'dir (`index.html` ve `2025.html`). Harita, tablolar, grafikler ve yorumlar dosyaların içindedir; sayfalar çevrimdışı açılabilir ve gösterim için hiçbir dış kaynak (CDN, font, betik) yüklemez.

## Öne çıkan sonuçlar

| Seçim | Sonuç | Katılım |
|---|---|---|
| 2015 2. tur | Akıncı **%60,50** (67.032) — Eroğlu %39,50 (43.763) | %64,12 |
| 2020 2. tur | Tatar **%51,69** (67.322) — Akıncı %48,31 (62.910) | %67,29 |
| 2025 tek tur | Erhürman **%62,76** geçerli oy (87.137) — Tatar %35,81 (49.714) | %64,82 |

- 2020 2. tur iki adayın toplamı 130.232 oydur; iki yönlü pay Tatar %51,69, Akıncı %48,31'dir.
- 2020 1. turda 11 aday yarışmış, Akıncı ve Tatar dışındaki 9 adayın toplam 41.985 oyu (geçerli oyun %37,85'i) iki yönlü payın dışında tutulmuştur.
- 2025'te 8 aday yarışmış, Erhürman ve Tatar dışındaki 6 adayın toplam 1.988 oyu (geçerli oyun %1,43'ü) iki yönlü payın dışında tutulmuştur. Erhürman'ın iki yönlü payı %63,67, Tatar'ın %36,33'tür.

## Veri dosyaları

Ayrıntılı açıklama ve indirme sayfası: <https://ryucel.github.io/kktc-cumhurbaskanligi-secim-raporu/veri/>

| Dosya | İçerik |
|---|---|
| [`2020_Secim_Verileri.xlsx`](2020_Secim_Verileri.xlsx) | Biçimlendirilmiş 10 sayfalık Excel çalışma kitabı |
| [`veri/ozet.json`](veri/ozet.json) | Raporun hesaplanmış özeti, meta veriler, toplamlar, harita metrikleri ve QA kontrolleri |
| [`veri/2020_sandik.csv`](veri/2020_sandik.csv) | 2020 1. ve 2. tur sandık bazında 738 satır |
| [`veri/2020_mahalle.csv`](veri/2020_mahalle.csv) | 2020 mahalle düzeyinde 238 satır |
| [`veri/2020_ilce.csv`](veri/2020_ilce.csv) | 2020 ilçe düzeyinde 6 satır |
| [`veri/2015_2020_mahalle.csv`](veri/2015_2020_mahalle.csv) | 2015 R2 → 2020 R2 mahalle karşılaştırması, 238 satır |
| [`veri/2020_adaylar.csv`](veri/2020_adaylar.csv) | 2015 ve 2020 cumhurbaşkanlığı adayları, 22 satır |
| [`veri/2025_sandik.csv`](veri/2025_sandik.csv) | 2025 sandık bazında 777 satır |
| [`veri/2025_mahalle.csv`](veri/2025_mahalle.csv) | 2025 mahalle düzeyinde 238 satır |
| [`veri/2025_2020_mahalle.csv`](veri/2025_2020_mahalle.csv) | 2020 R2 → 2025 mahalle karşılaştırması, 238 satır |
| [`veri/2025_adaylar.csv`](veri/2025_adaylar.csv) | 2025 adayları, 8 satır |

CSV dosyaları UTF-8 (BOM'lu), virgülle ayrılmış ve başlık satırlıdır. Tüm oranlar kaynak toplamların `sum / sum` bölümüyle hesaplanır; yüzde ortalaması alınmaz.

## Kaynaklar, kapsam ve sınırlar

- **2015:** Yalnızca gerçek 2015 `.xls` sandık verisi kullanıldı; yanlış etiketli `Sandik Detaylari.xlsx` (2025 verisi) dışarıda bırakıldı. 2015 için 693 sandık vardır.
- **2020:** Yalnızca `CUMHURBASKANLIGI` sandık PDF'leri kullanıldı; `REFERANDUM` PDF'leri halk oylaması oldukları için kapsam dışıdır. 2020 için 738 sandık vardır.
- **2025:** `SANDIK_BAZINDA` PDF'leri (6 ilçe) ve ulusal özet PDF'i kullanıldı; 777 sandık vardır. `Sandik Detaylari.xlsx` yalnızca PDF satır doğrulaması için kullanıldı.
- **Yıllar arası karşılaştırma:** Sandık numaraları yıllar arasında örtüşmediği için 2015–2020 ve 2020–2025 karşılaştırmaları yalnızca mahalle düzeyinde yapılır.
- **Tarihsel etiketler:** Kaynak belgelerdeki parti etiketleri değiştirilmeden korunur (ör. 2015 Eroğlu `BAĞ`; 2025 Tatar `BAĞ 6`).
- **Veri kalitesi:** Kaynak belgelerdeki tutarsızlıklar silinmez veya düzeltilmez; işaretlenerek korunur. Örnekler: 2020 1. tur Girne 49 Dikmen-Güngör (17 kayıtlı, 19 kullanan, %111,8 katılım); 2025 Lefkoşa 116 Göçmenköy (kayıtlı 257, kullanan 161, kullanılmayan 99; 3 fark); 2025 Girne 42 Dikmen-Güngör (23 kayıtlı, 24 kullanan, %104,35 katılım). Ayrıntılar rapordaki "Yöntem ve Kaynaklar" bölümünde ve `ozet.json` içindeki QA kayıtlarındadır.
- **Harita:** 16 çok mahalleli poligon, 23 çok poligonlu mahalle ve 269 mahalle–poligon bağlantısı vardır; mahalle değerleri bağlı poligonlara aynen uygulanır.

## Yorumların niteliği

Raporlardaki beş "Yorum" bloğu model tarafından üretilmiş yorumlardır; resmî bir değerlendirme veya seçim otoritesi görüşü değildir. Bloklarda kullanılan sayılar raporun kendi hesaplarına dayanır ve her bloğun altında `Yorum sahibi: DeepSeek V4.1 Flash 1214 Free` ibaresi yer alır.

## Yeniden yayınlama

Bu depo yayımlanan siteyi içerir: kökte `index.html` (2020), `2025.html` (2025), `og.png`, `og-2025.png`, `2020_Secim_Verileri.xlsx`; `veri/` altında CSV/JSON dosyaları ve veri indirme sayfası. GitHub Pages klasik yayını `main` dalının kökünden yapılır; `.nojekyll` dosyası olduğu gibi yayımlanmayı sağlar.

```bash
git clone https://github.com/RYucel/kktc-cumhurbaskanligi-secim-raporu.git
```

Raporları çevrimdışı incelemek için `index.html` ve `2025.html` dosyalarını aynı klasöre indirip tarayıcıda açmanız yeterlidir. Verileri kendi çalışmanızda kullanırken lütfen rapora ve kaynak belgelere atıf yapın.
