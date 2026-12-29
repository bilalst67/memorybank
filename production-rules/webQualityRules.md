# Canlı Web Kalite Kuralları (Production Web Quality Rules)

> **Kapsam:** Çoğunlukla web sitesi projeleri için canlıya çıkışta zorunlu performans, SEO, erişilebilirlik ve yasal uyum kuralları (#29–#32). İlgili skill'ler `skillsMap.md` üzerinden çağrılır.

## Web Kalite Kuralları (29–32)

### 29. Core Web Vitals & Varlık Optimizasyonu
- **Hedef Metrikler (Mobil & Masaüstü):** `LCP < 2.5s`, `INP < 200ms`, `CLS < 0.1`.
- **Görseller:** Modern format (`WebP`/`AVIF`), uygun çözünürlük (`srcset`/responsive), `width` ve `height` (veya `aspect-ratio`), ekran altı görsellerde `loading="lazy"`, hero görselde öncelikli yükleme (`priority` / `fetchpriority="high"`).
- **Fontlar:** `tipography.md` uyarınca en fazla `2` aile, `font-display: swap`, Türkçe `latin-ext` alt kümesi ve fallback metrik eşlemesi (`fix-layout-shift`).
- **Önbellekleme & Sıkıştırma:** Gzip/Brotli açık; hash'li statik varlıklarda uzun `Cache-Control` (`immutable`), HTML'de doğru yeniden doğrulama stratejisi.
- **Animasyon & JS:** Bundle bölme (code splitting), gereksiz üçüncü parti script'leri erteleme, yalnızca GPU-composite animasyon (`animation-performance`).

### 30. Teknik SEO & Sosyal Paylaşım
- Her sayfada benzersiz ve anlamlı `<title>` (`~50–60` karakter) ve `<meta name="description">` (`~140–160` karakter).
- Doğru `canonical` URL, anlamlı tekil `<h1>`, temiz semantic HTML (`header`, `nav`, `main`, `article`, `footer`).
- Open Graph (`og:title`, `og:description`, `og:image`, `og:url`) ve Twitter Card etiketleri.
- Güncel `sitemap.xml`, doğru yapılandırılmış `robots.txt` (staging/admin kapalı, canlı açık).
- Uygun sayfalar için `JSON-LD` yapısal veri (Organization, Product, FAQ, Breadcrumb vb.).
- Eksiksiz favicon seti (`favicon.ico`, Apple touch icon, manifest) ve kırık link = `0`.
- **Otomatik Denetim & AI/GEO:** Canlı öncesi `seo-audit` (398 kural) ile teknik SEO/erişilebilirlik/performans taraması yapılır; `ai-seo` ile AI bot erişimi, `llms.txt` ve alıntılanabilir içerik yapısı doğrulanır.

### 31. Erişilebilirlik (WCAG 2.1 AA) & Responsive
- Tam klavye navigasyonu (`Tab`, `Shift+Tab`, `Enter`, `Space`, `Esc`) ve görünür odak halkası (`:focus-visible`).
- `colorPalette.md` kontrast oranları: normal metin `>= 4.5:1`, büyük metin/UI `>= 3:1`.
- Tüm görsellerde anlamlı `alt` (dekoratifse `alt=""`), ikon butonlarda `aria-label`, form alanlarında `<label>`.
- `prefers-reduced-motion: reduce` desteği zorunludur.
- `320px – 1920px` arası yatay kaydırma veya kesilme yok (`impeccable`, `break-ui`, `unslop`).

### 32. Yasal Uyum (KVKK / GDPR) & Çerez Yönetimi
- Erişilebilir Gizlilik Politikası / Aydınlatma Metni, Kullanım Koşulları ve Çerez Politikası sayfaları yayında.
- Zorunlu olmayan analitik/reklam/pazarlama script'leri kullanıcı **açık onayı olmadan** yüklenmez.
- Formlarda aydınlatma/iletişim onayı açık ve önceden işaretlenmemiş (*unchecked*) olur.
- Kullanıcının veri erişim/silme talebi iletebileceği gerçek iletişim kanalı tanımlıdır.

## Hızlı Kalite Checklist

- [ ] #29 Core Web Vitals, görsel/font/cache optimizasyonu doğrulandı.
- [ ] #30 Teknik SEO, OG, `sitemap.xml`, `robots.txt`, JSON-LD ve favicon doğrulandı.
- [ ] #31 WCAG 2.1 AA, klavye, kontrast, ARIA ve responsive (`320–1920px`) doğrulandı.
- [ ] #32 KVKK/GDPR sayfaları, çerez onayı ve form onayları doğrulandı.
