# Canlıya Almadan Önce Yazılacak ve Çalıştırılacak Testler (Pre-Launch Tests)

> **Go-Live Test Kapısı:** Bu dosyadaki kritik testler yazılmadan ve yeşil geçmeden hiçbir proje canlıya alınmaz. Her madde kanıtla (test çıktısı, ekran görüntüsü veya ölçüm skoru) işaretlenir.

## 1. Birim & Bileşen Testleri (Unit / Integration)

- [ ] **Domain / İş Kuralları:** Hesaplama, fiyat/indirim, durum geçişi ve edge-case'ler (boş, sıfır, negatif, sınır değer).
- [ ] **Form & Şema Doğrulaması:** Geçerli ve geçersiz tüm girdilerde istemci + sunucu şema testleri (zorunlu alan, format, max uzunluk).
- [ ] **Yetki & Sahiplik Yardımcıları:** `admin` rol kontrolü ve `own data only` (sahiplik) filtrelerinin birim testleri.
- [ ] **Hata & Boş Durumlar:** Loading, empty, error ve timeout durumlarında bileşenlerin çökmeden anlamlı UI üretmesi.

## 2. E2E & Tarayıcı Akış Testleri (`webapp-testing` / Playwright)

- [ ] **Kritik Kullanıcı Yolculukları:** Ana sayfa yüklenmesi, navigasyon, CTA akışı, iletişim/kayıt/giriş formu gönderimi.
- [ ] **Konsol ve Ağ Temizliği:** Tüm ana sayfalarda `console.error = 0`, yakalanmamış exception = `0`, beklenmeyen `4xx/5xx` ağ isteği = `0`.
- [ ] **Görsel Doğrulama:** Masaüstü (`1440px`) ve mobil (`375px`) tam sayfa ekran görüntüleri incelendi.
- [ ] **Tarayıcı Kapatma / Geri / Yenileme:** Form veya rota yenilendiğinde (F5) uygulama tutarlı durumunu koruyor.

## 3. En Kötü Durum UI Stres Testi (`break-ui`)

- [ ] **Aşırı Uzun Metin & Kırılamayan Diziler:** Çok uzun isimler, e-postalar, URL'ler yatay taşma (`overflow-x`) yaratmıyor.
- [ ] **Boş / Tek / Dev Veri:** `0` öğe, `1` öğe, tek harfli isim, eksik opsiyonel alan ve çok büyük sayılarda (`999999999`) layout bozulmuyor.
- [ ] **Çoklu Dil & Emoji:** Türkçe karakterler (`ğşİöüç`), farklı alfabeler ve emoji dizileri doğru hizalanıyor.
- [ ] **Uzun Etiket / Buton:** Metin sarma (`wrap`) veya güvenli kırpma (`truncate` + erişilebilir tam metin) düzgün çalışıyor.

## 4. Layout Shift / CLS Testi (`fix-layout-shift`)

- [ ] **Soğuk & Yavaş Ağ Yüklemesi:** Cache kapalı, yavaş bağlantıda mobil (`375px`) ve masaüstü (`1440px`) test edildi.
- [ ] **Font & Görsel Kayması:** Görsellerde `width`/`height` (veya `aspect-ratio`) var; web font geçişi `CLS < 0.1` içinde.
- [ ] **Etkileşim Sonrası Kayma:** Buton/tab/filtre/modal açılış ve sayaç güncellemelerinde komşu öğeler zıplamıyor.

## 5. Animasyon Performansı Testi (`animation-performance`)

- [ ] **Composite-Only:** `width`, `height`, `top`, `left`, `margin`, `padding` yerine yalnızca `transform` ve `opacity` animasyonlanıyor.
- [ ] **Akıcılık:** Etkileşimlerde frame düşmesi/takılma (jank) yok (`60fps` hedefi).
- [ ] **Azaltılmış Hareket:** `prefers-reduced-motion: reduce` aktifken gereksiz hareketler kapanıyor/sadeleşiyor.

## 6. Güvenlik & Yetki Doğrulama Testleri (`securityRules.md`)

- [ ] **Auth & Admin Koruması:** Oturumsuz veya normal kullanıcı `/admin` ve korumalı API uçlarına erişince `401`/`403` alıyor.
- [ ] **Own Data Only (IDOR):** Kullanıcı A'nın token'ıyla Kullanıcı B'nin ID'si sorgulandığında/güncellendiğinde erişim reddediliyor.
- [ ] **XSS & Form Sanitizasyonu:** `<script>`, `onerror=` gibi payload'lar zararsız metin olarak işleniyor, çalıştırılmıyor.
- [ ] **Rate Limit:** Auth ve form uçlarına art arda istek atıldığında `429 Too Many Requests` dönüyor.
- [ ] **CORS & Security Headers:** İzin dışı origin reddediliyor; CSP, HSTS, `X-Frame-Options`, `nosniff`, `Referrer-Policy` mevcut.
- [ ] **Exposed Files & Debug:** `/.env`, `/.git`, source map'ler erişilemiyor (`403`/`404`); yanıtlarda stack trace yok.

## 7. Erişilebilirlik, Responsive, SEO & Build (`impeccable`, `unslop`, `seo-audit`)

- [ ] **Klavye & Odak:** Tüm etkileşimler `Tab`/`Enter`/`Esc` ile erişilebilir; görünür focus halkası var.
- [ ] **Kontrast & Etiketler:** `colorPalette.md` WCAG AA oranları sağlandı; görsellerde `alt`, form alanlarında `<label>` var.
- [ ] **Responsive:** `320px – 1920px` arası yatay kaydırma veya üst üste binme yok.
- [ ] **Production Build & Tip:** `lint`, `typecheck` ve `build` sıfır hatayla geçti.
- [ ] **SEO & Linkler:** Benzersiz `title`/`description`, OG etiketleri, favicon, `sitemap.xml`, `robots.txt`, özel `404`, kırık link = `0` (`seo-audit` + `ai-seo` AI/GEO kontrolü).

## 8. Test Sonuç Kayıt Tablosu

| Test Katmanı | Komut / Araç | Tarih | Sonuç | Kanıt / Not |
| :--- | :--- | :--- | :--- | :--- |
| Unit / Integration | `[npm run test]` | `[YYYY-AA-GG]` | `- [ ] Geçti` | `[-]` |
| Playwright E2E | `[npm run test:e2e]` | `[YYYY-AA-GG]` | `- [ ] Geçti` | `[-]` |
| `break-ui` Stres | `[Stres senaryoları]` | `[YYYY-AA-GG]` | `- [ ] Geçti` | `[-]` |
| `fix-layout-shift` CLS | `[Mobil/Masaüstü CLS]` | `[YYYY-AA-GG]` | `- [ ] Geçti` | `[Örn: 0.02]` |
| Güvenlik & Headers | `[Curl/Audit/Gitleaks]` | `[YYYY-AA-GG]` | `- [ ] Geçti` | `[-]` |
| Build / Lighthouse | `[npm run build / LH]` | `[YYYY-AA-GG]` | `- [ ] Geçti` | `[-]` |
| SEO & AI Hazırlık | `[seo-audit / seomator]` | `[YYYY-AA-GG]` | `- [ ] Geçti` | `[-]` |
