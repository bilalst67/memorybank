# Memory Bank Kullanım Rehberi ve Başlatma Promptu

Bu klasör, çoğunlukla **web sitesi ve web uygulaması** projelerinde kullanılmak üzere hazırlanmış tekrar kullanılabilir Antigravity Memory Bank şablonudur.

## 1. Memory Bank Nasıl Kullanılır? (Adım Adım)

1. **Proje Köküne Kopyala:** Bu klasörün içindeki tüm dosya ve klasörleri (`AGENTS.md`, `.gitignore`, `.env.example`, diğer `.md` dosyaları ve `production-rules/`) yeni projenin **kök dizinine** kopyala.
   - `AGENTS.md` dosyasının proje kökünde olması önemlidir; Antigravity bu dosyayı her oturumda otomatik okur.
   - `.gitignore` ve `.env.example` gizli anahtarların Git'e sızmasını ilk dakikadan engeller.
2. **Başlatma Promptunu Gönder:** Aşağıdaki **Yeni Proje Başlatma Promptu**'nu kopyalayıp Antigravity'ye gönder.
3. **Soruları Yanıtla:** Antigravity senden henüz kod yazmadan önce eksik bilgileri toplamak için numaralı sorular sorar (proje fikri, hedef kitle, sayfalar/SEO/içerik, teknoloji yığını, tasarım/renk/tipografi/hareket yönü, referans tercihi, auth/admin/ödeme ihtiyacı vb.).
4. **Şablonları Otomatik Doldurt ve Onayla:** Cevaplarını verdikten sonra Antigravity, `skillsMap.md` içindeki ilgili tasarım skill'lerini okuyarak tüm şablon dosyalarını (`projectBrief.md`, `techStack.md`, `colorPalette.md`, `tipography.md`, `designSystem.md`, `contentAndSeo.md`, `references.md`, `activeContext.md`) doldurur ve onayına sunar.
5. **Geliştirmeye Başla:** Sen onay verdikten sonra `rule.md` kurallarına (`< 200` satır, Clean Architecture, SOLID, Analiz-Önce) uyarak kodlama başlar.
6. **Canlıya Almadan Önce Doğrula:** Yayın öncesinde aşağıdaki **Canlıya Çıkış Promptu**'nu göndererek `preLaunchTests.md` testlerini ve `production-rules/` altındaki 32 kuralı çalıştırıp raporlat.

> **İpucu:** İstediğin zaman `/grill-me` komutunu kullanarak soru-cevap sürecini daha etkileşimli bir mülakata çevirebilir, karmaşık kurulumlarda `/plan` ile önce adım adım plan isteyebilirsin.

---

## 2. Kopyala-Yapıştır: Yeni Proje Başlatma Promptu

Yeni bir projeyi başlatırken Antigravity'ye **birebir bu promptu** gönder:

```text
Bu proje kökündeki Memory Bank yapısını kullanacağız.

Lütfen şu adımları sırasıyla uygula ve henüz kod yazmaya veya dosya düzenlemeye BAŞLAMA:
1. Önce `AGENTS.md` dosyasını ve ardından tüm Memory Bank dosyalarını (`projectBrief.md`, `techStack.md`, `colorPalette.md`, `tipography.md`, `designSystem.md`, `contentAndSeo.md`, `references.md`, `rule.md`, `skillsMap.md`, `preLaunchTests.md`, `activeContext.md`, `.gitignore`, `.env.example` ve `production-rules/` altındaki 3 dosyayı) oku.
2. Soru listesini çıkarmadan önce `skillsMap.md` içindeki ilgili başlangıç/tasarım skill'lerinin (`hallmark`, `impeccable`, `frontend-design`, `unslop`) `SKILL.md` dosyalarını da oku.
3. Hem Memory Bank'teki tüm `[Doldurulacak]` alanları hem de okuduğun skill'lerin talep ettiği kritik bilgileri (tasarım/marka yönü, anti-referanslar, hiyerarşi, ton vb.) tek bir sade, kısa ve numaralı soru listesinde birleştirip bana sor:
   - Proje adı, 1-2 cümlelik amacı/özeti, hedef kitle ve marka sesi/dil tonu
   - İstenen sayfalar/akışlar, ana CTA'lar, sayfa metin/SEO/görsel ihtiyaçları, dil desteği ve varsa kapsam dışı (non-goals) maddeler
   - Tercih ettiğim teknolojiler (bilmiyorsam bana öneri sun), performans veya hosting kısıtları
   - Görsel/tasarım yönü, renk, tipografi ve animasyon/hareket yoğunluğu tercihleri (kararsızsam benim yerime seçenek öner)
   - **Tasarım/stil için referans (web sitesi linki, ekran görüntüsü, Figma vb.) vermek ister misin, yoksa referanssız sıfırdan özgün tasarım mı yapalım?** (Cevabımı ve varsa link/dosyaları `references.md` içine kaydet; vermek istemezsem referanssız devam et.)
   - Kullanıcı girişi (auth), admin paneli, veritabanı, form, dosya yükleme veya ödeme gibi canlı ortam gereksinimleri
   - Mevcut kod veya teknik doküman varsa bunların konumları
4. Ben cevapları verdikten sonra hem ilgili skill'lerin yönergelerini hem Memory Bank kurallarını birlikte uygulayarak renk paleti, tipografi, tasarım sistemi (`designSystem.md`) ve içerik/SEO (`contentAndSeo.md`) önerilerini hazırla.
5. `projectBrief.md`, `techStack.md`, `colorPalette.md`, `tipography.md`, `designSystem.md`, `contentAndSeo.md`, `references.md`, `activeContext.md` ve gerekiyorsa `.env.example` / `.gitignore` güncellemelerini (her dosya 200 satırdan az kalacak şekilde) bana özetle ve onayımı bekle.
6. Benden açık onay almadan kaynak kod yazmaya başlama.
```

---

## 3. Günlük Kullanım İçin Kısa Hazır Promptlar

### Oturuma Devam Promptu (Her Yeni Konuşmada)
```text
`AGENTS.md`, `activeContext.md` ve `rule.md` dosyalarını oku.
Mevcut durumu, son kararları ve sıradaki adımı 3-4 maddede özetle; onay verirsem sıradaki adımdan devam edelim.
```

### Canlıya Çıkış (Go-Live) Kontrol Promptu
```text
Projeyi canlıya almadan önce tam denetim yap:
1. `preLaunchTests.md` içindeki tüm test katmanlarını (`webapp-testing`, `break-ui`, `fix-layout-shift`, `animation-performance`, `impeccable`, `seo-audit`) yaz/çalıştır ve kanıtlarıyla raporla.
2. `production-rules/securityRules.md` (#1–#24), `deployRules.md` (#25–#28) ve `webQualityRules.md` (#29–#32) kurallarının tamamını kontrol et.
3. Eksik veya başarısız her maddeyi listele; tüm kritik maddeler yeşil olmadan canlıya hazır deme.
```

### Tasarım / Renk / Tipografi / Sistem Revizyon Promptu
```text
`skillsMap.md` uyarınca ilgili tasarım skill'lerini (`impeccable`, `unslop`, `frontend-design`/`hallmark`, `emil-design-eng`) oku; ardından `colorPalette.md`, `tipography.md` ve `designSystem.md` dosyalarını inceleyip iyileştirme önerilerini sun. Onaylamadan değişiklik yapma.
```

---

## 4. Hızlı Kurallar Hatırlatması

- **200 Satır Sınırı:** Hem tüm `.md` Memory Bank dosyaları hem tüm kaynak kod dosyaları **200 satırdan az** olmalıdır.
- **Sıfır Gizli Bilgi:** Hiçbir `.md` dosyasına veya repoya gerçek API anahtarı, şifre, token veya DB bağlantısı yazma; sadece anahtar adını `.env.example` / `techStack.md` içine kaydet.
- **Dosya Haritası:** Hangi dosyanın ne işe yaradığı ve ne zaman kullanılacağı [AGENTS.md](AGENTS.md) içindeki tabloda özetlenmiştir.
- **Canlı Kapısı:** `preLaunchTests.md` + `production-rules/` altındaki 32 kural doğrulanmadan hiçbir proje canlıya alınmış kabul edilmez.
