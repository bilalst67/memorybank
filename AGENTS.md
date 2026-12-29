# AGENTS.md — Web Projeleri Memory Bank Üst Orkestratörü

Bu dosya, Antigravity'nin her oturumda otomatik okuduğu **en üst seviye yönlendirici**dir. Bu klasör çoğunlukla **web sitesi ve web uygulaması** projeleri için tekrar kullanılabilir başlangıç Memory Bank şablonudur.

> **Nasıl Kullanılır:** Yeni bir web projesine başlarken bu klasörü proje köküne kopyala, şablon alanlarını (`[Doldurulacak]`) doldur ve geliştirme boyunca aşağıdaki kurallara kesinlikle uy.

## 1. Dosya Haritası (Ne İşe Yarar & Ne Zaman Kullanılır)

| Dosya | Ne İşe Yarar? | Ne Zaman Okunur? | Ne Zaman Güncellenir? |
| :--- | :--- | :--- | :--- |
| `AGENTS.md` | Üst orkestratör; tüm dosyaları, yaşam döngüsünü ve evrensel kuralları bağlar. | Her oturum başında (otomatik). | Memory Bank yapısına yeni dosya/kural eklenince. |
| `README.md` | Memory Bank kullanım rehberi ve kopyala-yapıştır proje başlatma promptları. | İlk kurulum ve yeni projeye başlarken. | Başlatma akışı veya hazır promptlar değişince. |
| `activeContext.md` | Tamamlananlar, sıradaki adımlar, son kararlar ve açık engeller. | Her oturum başında. | Her anlamlı görev/karar sonunda. |
| `projectBrief.md` | Proje amacı, hedef kitle, marka sesi, sayfa haritası ve KPI'lar. | Proje başlangıcı ve kapsam değişiminde. | Hedef, sayfa veya marka yönü değişince. |
| `techStack.md` | Teknolojiler, Clean Architecture klasör ağacı, performans hedefleri, `.env` anahtar listesi. | Mimari karar, paket ekleme ve kurulumda. | Stack, klasör yapısı veya env anahtarı değişince. |
| `colorPalette.md` | Primary/Secondary/Accent/Surface/Text renkleri, kontrast ve CSS/Tailwind token'ları. | Her UI/tasarım işinde. | Renk token'ı veya tema değişince. |
| `tipography.md` | Heading/Body fontları, ölçek (`clamp()`), satır yüksekliği ve CLS önleme kuralları. | Her tipografi/metin/layout işinde. | Font veya ölçek kararı değişince. |
| `designSystem.md` | Spacing, radius, gölge, breakpoint, etkileşim durumları ve hareket token'ları. | Her bileşen/layout/animasyon işinde. | Tasarım token'ı veya hareket dili değişince. |
| `contentAndSeo.md` | Sayfa bazlı `<title>`, meta açıklama, `H1`, CTA, OG, JSON-LD ve görsel planı. | Sayfa içeriği ve SEO kurulumunda. | Sayfa, metin veya SEO hedefi değişince. |
| `references.md` | Opsiyonel tasarım/web sitesi referansları, anti-referanslar ve referanslı/referanssız tercih kaydı. | Proje başlangıcı ve her UI/tasarım işinde. | Referans tercihi veya linkleri değişince. |
| `.gitignore` / `.env.example` | Secret sızıntısını önleyen Git hariç tutma ve anahtar-isim şablonu (gerçek değer yok). | Proje kurulumu ve env/deploy işinde. | Yeni env anahtarı veya araç eklenince. |
| `rule.md` | Analiz-Önce, `< 200` satır, Clean Architecture, Clean Code, SOLID ve anti-spagetti kuralları. | Her kod yazma ve düzenleme öncesinde. | Yeni geliştirme standardı belirlendiğinde. |
| `skillsMap.md` | 35 aktif + 1 manuel Antigravity skill envanteri ve görev → skill karar matrisi. | Tasarım, backend, metin, SEO, animasyon, test veya yeni iş türü başında. | Yeni skill eklendiğinde/kaldırıldığında. |
| `preLaunchTests.md` | Canlı öncesi zorunlu test katmanları (Unit, Playwright E2E, `break-ui`, CLS, güvenlik, SEO). | Test yazarken ve canlıya çıkmadan önce. | Her test turu ve doğrulama sonrasında. |
| `production-rules/securityRules.md` | Canlı ortam güvenlik kuralları (#1–#24; kullanıcı temelleri + tamamlayıcılar). | Backend/auth/API/form kodu ve canlı öncesi. | Güvenlik denetimi ve sertleştirme sonrası. |
| `production-rules/deployRules.md` | Yedekleme, rollback, izleme, hata sayfaları, CI/CD ve Go-Live kapısı (#25–#28). | Deploy, CI/CD ve canlıya çıkış aşamasında. | Altyapı veya dağıtım süreci değişince. |
| `production-rules/webQualityRules.md` | Core Web Vitals, teknik SEO, WCAG erişilebilirlik ve KVKK/çerez uyumu (#29–#32). | Sayfa geliştirme sonu ve canlı öncesi. | Performans/SEO/yasal denetim sonrası. |

## 2. Yaşam Döngüsü ve Çalışma Sırası

### Faz A — Oturum Açılışı
1. `AGENTS.md` (bu dosya) ile bağlamı kur.
2. `activeContext.md` okuyarak son kalınan noktayı ve açık kararları öğren.
3. `rule.md` kurallarını hatırla; gerekiyorsa `projectBrief.md` ve `techStack.md` dosyalarına bak.

### Faz B — Yeni Proje & Tasarım Kurulumu
1. `projectBrief.md` alanlarını netleştir (Proje adı, amaç, kitle, dil tonu, sayfa haritası).
2. Kullanıcıya referans verip vermeyeceğini sor ve kararını/linklerini `references.md` içine kaydet (istemezse referanssız özgün tasarım seç).
3. `skillsMap.md` matrisinden ilgili tasarım skill'lerini seç ve `SKILL.md` dosyalarını oku (`hallmark`, `frontend-design`, `impeccable`, `unslop`, `theme-factory`).
4. Tasarım kararlarını `colorPalette.md`, `tipography.md` ve `designSystem.md` dosyalarına kaydet; hard-coded değer yerine token tanımla.
5. `contentAndSeo.md` içinde sayfa başlık/meta/H1/CTA ve görsel planını (`copy-editing`, `ai-seo`), `techStack.md` içinde klasör yapısını, paket seçimini (`pick-ui-library`) ve performans hedeflerini sabitle (`.gitignore` ve `.env.example` kontrolüyle).

### Faz C — Geliştirme (Coding Loop)
1. **Analiz-Önce:** İlgili mevcut dosyaları ve bağımlılıkları oku; körlemesine sıfırdan yazma, sadece hedefli değişiklik yap.
2. **Mimari & Kalite:** `rule.md` içindeki `< 200` satır, Clean Architecture, SOLID ve anti-spagetti kurallarına uy.
3. **Hareket & UI Cilası:** Animasyon ve mikro etkileşimlerde `skillsMap.md`'deki `animate`, `choreograph`, `emil-design-eng`, `animation-performance` skill'lerini oku.
4. **Güvenli Kodlama & Backend:** API/auth/form/DB dokunuşlarında `backend-dev-guidelines` (katmanlı mimari + Zod doğrulama) ve `production-rules/securityRules.md` (#1–#24) kurallarını en baştan uygula.

### Faz D — Canlıya Alma Kapısı (Go-Live Gate)
Canlıya çıkılmadan önce sırasıyla tamamlanmadan **deploy onayı verilmez**:
1. `preLaunchTests.md` testlerini yaz ve çalıştır (`webapp-testing`, `break-ui`, `fix-layout-shift`, `animation-performance`, `impeccable`, `seo-audit`).
2. `production-rules/securityRules.md` (#1–#24) tam güvenlik denetimini doğrula.
3. `production-rules/deployRules.md` (#25–#28) ve `production-rules/webQualityRules.md` (#29–#32) maddelerini doğrula.
4. Tüm test ve denetim kanıtlarını `preLaunchTests.md` ve `activeContext.md` içine kaydet.

### Faz E — Oturum Kapanışı
1. `activeContext.md` dosyasını güncelle: Tamamlananlar, Sıradaki Adımlar ve `YYYY-AA-GG - Karar` kaydı.
2. Değişen kurallar veya yeni env anahtarları varsa ilgili Memory Bank dosyasını senkronize et.

## 3. Tüm Dosyalar İçin Evrensel Kurallar

- **200 Satır Tavanı:** Hem tüm Memory Bank `.md` dosyaları hem tüm kaynak kod dosyaları **kesinlikle 200 satırdan az** olmalıdır. Sınır aşılacaksa sorumluluğa göre alt modüle/dosyaya böl.
- **Analiz-Önce Zorunluluğu:** Mevcut kodu okumadan, çağıranları ve yan etkilerini anlamadan düzenleme yapma.
- **Skill-Önce Zorunluluğu:** `skillsMap.md` kapsamında olan her görevde, uygulamaya geçmeden ilgili skill'in `SKILL.md` dosyasını oku.
- **Sıfır Gizli Bilgi (No Secrets):** Hiçbir `.md` dosyasına veya kaynak koda gerçek API anahtarı, şifre, token veya bağlantı dizesi yazma.
- **Kanıt-Önce Raporlama:** Testi çalıştırmadan "geçti", build almadan "hazır", tarama yapmadan "güvenli" deme.
- **Web Odaklı Varsayılan:** Tüm kararlar responsive (320px–1920px), erişilebilir (WCAG AA), hızlı (Core Web Vitals) ve SEO uyumlu web siteleri için optimize edilir.
- **Üretim Onayı Kuralı:** `preLaunchTests.md` + `production-rules/` altındaki 32 kural doğrulanmadan hiçbir proje canlıya alınmış kabul edilmez.
