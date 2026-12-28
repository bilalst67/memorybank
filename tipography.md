# Tipografi (Typography)

> **Kullanım:** Başlık ve gövde fontlarını, ölçek mantığını ve web font performans ayarlarını burada sabitle. Font yükleme kaynaklı ekran sıçramaları (CLS) sıfıra yakın tutulmalıdır.

## 1. Font Aileleri

- **Başlık Fontu (Heading):** `[Doldurulacak — Font adı, kalınlık: Örn: Bold (700) / SemiBold (600), fallback]`
- **Gövde Fontu (Body):** `[Doldurulacak — Font adı, kalınlık: Örn: Regular (400) / Medium (500), fallback]`
- **Monospace Fontu (Varsa kod/rakam için):** `[Doldurulacak — Örn: JetBrains Mono / sistem mono]`
- **Kural:** Projede en fazla **`2` ana font ailesi** ve yalnızca gerçekten kullanılan ağırlıklar yüklenir.

## 2. Ölçek / Boyut Mantığı (Responsive `clamp()` Dahil)

| Seviye | Kullanım | Boyut (Örnek / Fluid) | Kalınlık | Satır Yüksekliği | Harf Aralığı |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **H1 (Display)** | Hero ana başlık | `clamp(2rem, 4vw + 1rem, 3.5rem)` (`32–56px`) | `700` | `1.1` | `-0.02em` |
| **H2** | Bölüm başlığı | `clamp(1.6rem, 2.5vw + 1rem, 2.25rem)` (`26–36px`) | `600` | `1.2` | `-0.015em` |
| **H3** | Alt başlık / Kart | `clamp(1.25rem, 1.2vw + 1rem, 1.5rem)` (`20–24px`) | `600` | `1.3` | `-0.01em` |
| **H4** | Küçük başlık | `1.125rem` (`18px`) | `600` | `1.35` | `0` |
| **Body Large** | Giriş paragrafı | `1.125rem` (`18px`) | `400` | `1.6` | `0` |
| **Body** | Varsayılan metin | `1rem` (`16px` — mobilde min `16px`) | `400` | `1.5–1.6` | `0` |
| **Small** | Yardımcı / Meta | `0.875rem` (`14px`) | `400–500` | `1.5` | `0` |
| **Caption** | Etiket / Dipnot | `0.75rem` (`12px` — min okunabilir) | `500` | `1.4` | `0.01em` |

## 3. Özel Notlar ve Tipografi Kuralları

- **Harf Aralığı & Büyük Harf:** `[Doldurulacak — Örn: Başlıklarda sıkı tracking / Tümü büyük harf (ALL CAPS) kullanılmayacak veya yalnızca kısa rozetlerde]`
- **Satır Uzunluğu (Measure):** Okunabilirlik için uzun paragraflarda maksimum **`60–75ch`**.
- **Sayısal Hizalama:** Fiyat, sayaç, tablo ve metriklerde değişim anında titreme/kayma olmasın diye **`font-variant-numeric: tabular-nums`** kullanılır.
- **Türkçe Karakter Doğrulaması:** Seçilen fontta `ğ, Ğ, ş, Ş, ı, İ, ö, Ö, ü, Ü, ç, Ç` glifleri eksiksiz olmalıdır.
- **Başlık Hiyerarşisi:** Her sayfada **tek bir `<h1>`** bulunur; başlık seviyeleri atlanmaz (`H1 -> H2 -> H3`).

## 4. Web Font Performansı ve CLS Önleme

- **Self-Host / Preload:** Mümkünse fontları self-host et (veya Next Font / optimize loader kullan); kritik fontları preload et.
- **`font-display: swap`:** Metnin yükleme sırasında görünmez (FOIT) kalmasını engelle.
- **Fallback Metrik Eşleme:** `size-adjust` / `ascent-override` / `descent-override` (veya framework otomatik fallback ayarı) ile font geldiğinde metin satırlarının zıplamasını önle (`CLS < 0.1`).
- **Sadece Gerekli Alt Küme:** `latin` + `latin-ext` (Türkçe için zorunlu) alt kümelerini yükle; gereksiz dil dosyalarını dahil etme.

## 5. Zorunlu Skill Akışı (Tipografi Seçimi & Doğrulama)

Tipografi belirlerken, değiştirirken veya denetlerken `skillsMap.md` uyarınca ilgili skill'lerin `SKILL.md` dosyalarını oku:
- **`hallmark`:** Yeni web sayfası için özgün tipografi karakteri belirlerken.
- **`frontend-design`:** Templated varsayılanlar (sıradan kombinasyonlar) yerine niyetli font eşleşmesi kurarken.
- **`impeccable`:** Hiyerarşi, ritim, okunabilirlik ve ölçek dengesini denetlerken.
- **`unslop`:** Aşırı tracked uppercase etiketler, gradient başlıklar ve zayıf boyut hiyerarşisini temizlerken.
- **`fix-layout-shift`:** Font yüklemesi ve sayısal güncellemelerde oluşan layout shift/CLS sorunlarını tespit edip kalıcı çözerken.
