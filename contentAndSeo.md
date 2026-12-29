# İçerik ve SEO Planı (Content & SEO)

> **Kullanım:** [projectBrief.md](projectBrief.md) içindeki her sayfa için başlık, meta açıklama, tekil `<h1>`, CTA metni ve görsel ihtiyacını burada planla. Canlı öncesi teknik kontroller [webQualityRules.md](production-rules/webQualityRules.md) (#29, #30) üzerinden doğrulanır.

## 1. Sayfa Bazlı İçerik ve SEO Tablosu

| Rota | `<title>` (50–60 krk) | Meta Description (140–160 krk) | Tekil `<h1>` | Ana CTA Metni | Görsel / Medya Planı |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `/` | `[Marka Adı — Değer Önerisi]` | `[Kısa, harekete geçirici özet]` | `[Ana başlık]` | `[Örn: Ücretsiz Başla]` | `[Hero görsel / özgün illüstrasyon]` |
| `/hakkimizda` | `[Hakkımızda — Marka Adı]` | `[Ekip, hikâye ve güven özeti]` | `[Hikâyemiz]` | `[İletişime Geç]` | `[Ekip / ofis / soyut marka görseli]` |
| `/hizmetler` | `[Hizmetler — Marka Adı]` | `[Sunulan çözüm/ürün kapsamı]` | `[Çözümlerimiz]` | `[Teklif Al]` | `[Ürün / hizmet önizleme kartları]` |
| `/iletisim` | `[İletişim — Marka Adı]` | `[Ulaşım ve yanıt süresi bilgisi]` | `[İletişime Geçin]` | `[Mesaj Gönder]` | `[Gerekirse minimal harita/ikon]` |
| `/gizlilik` | `[Gizlilik Politikası — Marka]` | `[KVKK / GDPR veri işleme özeti]` | `[Gizlilik Politikası]` | `[-]` | `[Yok]` |

> **Kural:** Hiçbir iki sayfada aynı `<title>` veya `meta description` kullanılmaz. Placeholder ("Lorem ipsum") metin canlıya çıkmaz.

## 2. Teknik SEO & Sosyal Paylaşım Checklist

- [ ] **Canonical URL:** Her sayfada doğru mutlak `canonical` etiketi tanımlı.
- [ ] **Open Graph:** `og:title`, `og:description`, `og:image` (`1200x630px`), `og:url`, `og:type` ayarlı.
- [ ] **Twitter / X Card:** `twitter:card` (`summary_large_image`), başlık, açıklama ve görsel tanımlı.
- [ ] **Sitemap & Robots:** Dinamik/güncel `sitemap.xml` ve doğru `robots.txt` (staging/admin kapalı).
- [ ] **JSON-LD Yapısal Veri:** `[Organization / WebSite / Product / FAQ / BreadcrumbList]` şeması eklendi.
- [ ] **Favicon & Manifest:** `favicon.ico`, SVG ikon, Apple touch icon ve `site.webmanifest` hazır.
- [ ] **İç Linkleme & 404:** Anlamlı anchor metinleri, kırık link = `0`, özel `404` sayfası aktif.
- [ ] **AI/GEO Hazırlığı (`ai-seo`):** `llms.txt` değerlendirildi, AI bot erişimi açık, net/alıntılanabilir yanıt blokları eklendi.

## 3. Görsel ve Medya Kuralları

- **Format & Boyut:** `WebP`/`AVIF` öncelikli; gereksiz büyük ham dosyalar yüklenmez.
- **CLS Önleme:** Her `<img>`/medya öğesinde `width` ve `height` (veya `aspect-ratio`) tanımlanır.
- **Yükleme Stratejisi:** Ekran üstü hero görselinde öncelikli yükleme (`priority` / `fetchpriority="high"`), ekran altında `loading="lazy"`.
- **Erişilebilirlik:** İçerik taşıyan her görselde açıklayıcı `alt` metni; dekoratif görsellerde `alt=""`.
- **Özgün Görsel Üretimi:** Marka görseli/fotoğraf yoksa jenerik stok yerine gerekirse **`image-generator`** ile projeye özel hero/bölüm görseli üretilir.

## 4. Marka Mikro-Metin Tonu (UX Copy)

- **Buton Metinleri:** Fiil + net sonuç (örn. `"Gönder"` yerine `"Teklif Talebini Gönder"`).
- **Hata Mesajları:** Suçlayıcı değil yönlendirici (`"Geçersiz değer"` yerine `"Lütfen geçerli bir e-posta adresi girin"`).
- **Boş Durumlar:** Ne olmadığını ve sonraki adımı tek cümlede söyle.
- **İlgili Skiller:** Mevcut metin düzeltme ve AI-kalıbı ifade temizliğinde `copy-editing`; UX copy, hiyerarşi ve ton tutarlılığında `impeccable` ve `unslop`; teknik SEO denetiminde `seo-audit`; AI yanıtlarında görünürlükte `ai-seo` ilkelerini uygula.
