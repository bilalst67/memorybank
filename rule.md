# Geliştirme Kuralları (Antigravity Engineering Rules)

Bu dosya **geliştirme sürecindeki** bağlayıcı kodlama ve mimari kuralları içerir. Canlı ortam güvenliği, dağıtım ve web kalite standartları ayrı olarak `production-rules/` dizinindedir.

## 1. Analiz-Önce Protokolü (Körlemesine Kod Yazma Yasağı)

Kod üretmeden veya değiştirmeden önce her zaman şu sırayı uygula:
1. **Oku ve Haritala:** İlgili dosyaları, import zincirini, çağıranları ve mevcut tipleri oku.
2. **Etki Analizi Yap:** Değişikliğin hangi bileşen, hook, servis veya testi etkileyeceğini belirle.
3. **Minimal ve Hedefli Düzenle:** Mevcut çalışan kodu baştan eksiksiz yeniden yazma; sorunu mevcut mimariye uyumlu, en küçük temiz değişiklikle çöz.
4. **Varsayım Yapma:** Belirsiz API, tip veya dosya yapısını tahmin etme; önce dosyayı oku, netleşmezse sor.
5. **Doğrula:** Değişiklik sonrası ilgili test, tip kontrolü veya lint komutunu çalıştır.

## 2. Dosya Boyutu Kuralı (< 200 Satır)

- **Kesin Sınır:** Hem tüm kaynak kod dosyaları hem tüm Memory Bank `.md` dosyaları **200 satırdan az** olmalıdır.
- Bir dosya 160–180 satıra yaklaştığında yeni kod eklemek yerine sorumluluğuna göre alt bileşen, hook, servis veya yardımcı modüle böl.
- Bir fonksiyon mümkünse **30–40 satırı** geçmemeli; tek bir işi net şekilde yapmalıdır.

## 3. Clean Architecture & Katman Ayrımı

Bağımlılık yönü her zaman dıştan içe (`Presentation → Application → Domain ← Infrastructure`) olmalıdır:
- **Presentation (`components/`, `app/`):** Sadece arayüz, erişilebilirlik ve kullanıcı etkileşimi. Doğrudan DB sorgusu, ham `fetch` veya karmaşık iş kuralı koyma.
- **Application (`application/`, `hooks/`):** Kullanım senaryoları (use-case), durum akışı ve orkestrasyon.
- **Domain (`domain/`):** Saf iş kuralları, tip/interface'ler, sabitler ve doğrulama şemaları (framework bağımsız).
- **Infrastructure (`infrastructure/`):** HTTP client, veritabanı/ORM, auth adaptörü ve üçüncü parti servisler.

## 4. Clean Code ve SOLID Prensipleri

- **SRP (Single Responsibility):** Her dosya, sınıf, hook ve fonksiyon tek bir değişiklik nedenine sahip olmalı.
- **OCP (Open/Closed):** Yeni davranış eklerken çalışan çekirdeği bozmak yerine genişletilebilir yapı (composition/strategy) kur.
- **LSP (Liskov Substitution):** Alt tipler ve bileşen varyantları temel sözleşmeyi bozmamalı.
- **ISP (Interface Segregation):** Dev props/interface objeleri yerine ihtiyaca özel küçük tipler tanımla.
- **DIP (Dependency Inversion):** İş mantığını somut kütüphanelere değil soyut arayüz/servis sözleşmelerine bağla.
- **İsimlendirme:** Kısaltma veya belirsiz (`data`, `item`, `temp`, `doThing`) isimler yasak; niyet belirten İngilizce kod isimleri kullan.
- **Saf Fonksiyon & Erken Dönüş:** Yan etkileri sınırla; `early return` ile akışı düzleştir.

## 5. Anti-Spagetti Kuralları

- **DRY, KISS, YAGNI:** Tekrarlayan mantığı ortaklaştır, en basit çözümü seç, bugün gerekmeyen soyutlama ekleme.
- **Derinlik Sınırı:** En fazla **2–3 seviye** iç içe `if`/`for` bloğu; fazlasını yardımcı fonksiyona veya erken dönüşe ayır.
- **Magic Number / String Yasağı:** Sabit sayı, rol adı, rota, limit ve durum metinlerini `constants`/`enum` olarak tanımla.
- **Kopyala-Yapıştır Yasağı:** 2+ yerde tekrar eden blokları ortak bileşen/yardımcıya çıkar.
- **Prop-Drilling Yasağı:** 3 katmandan fazla prop taşıma; bileşim (`children`) veya uygun state/context kullan.
- **Temizlik:** Kullanılmayan import, ölü kod, yorum satırına alınmış eski kod ve geçici `console.log` bırakma.
- **Kapsam Disiplini:** Görev dışı dosyaları "düzeltme" adı altında gereksiz yere yeniden biçimlendirme veya refactor etme.

## 6. Temel Yazılım Bileşenlerinin Kullanımı

- **UI Bileşenleri:** Atomik, tekrar kullanılabilir, klavye/ekran okuyucu uyumlu (a11y) bileşenler yaz. Renk ve font değerlerini yalnızca `colorPalette.md` ve `tipography.md` token'larından al.
- **State Yönetimi:** Önce yerel bileşen state'i; sunucu verisini ayrı cache/query katmanında tut, yalnızca gerçekten paylaşılan UI state'ini global yap.
- **API / Servis Katmanı:** Tüm ağ istekleri merkezi, tip güvenli client üzerinden geçer; timeout, iptal (`AbortController`) ve standart hata formatı uygulanır.
- **Doğrulama & Hata Yönetimi:** Tüm form ve API girdileri şema ile (istemci + sunucu) doğrulanır. Hataları sessizce yutma (`catch {}` yasak); kullanıcıya anlaşılır mesaj göster, teknik detayı sızdırma.
- **Asenkron & Performans:** Gereksiz `useEffect` zincirleri ve paralel yapılabilecek sıralı `await` bloklarından kaçın. Yalnızca kanıtlanmış darboğazda memoization uygula.
- **Animasyon Kuralı:** Yalnızca GPU-composite özellikler (`transform`, `opacity`) animasyonlanır; `prefers-reduced-motion` zorunludur.

## 7. Skill ve Canlı Kuralları Bağlantısı

- **Skill Zorunluluğu:** Tasarım, renk, tipografi, kütüphane seçimi, `@astryxdesign` UI (`astryx`), backend/API/Prisma/Zod (`backend-dev-guidelines`), metin/SEO/AEO, animasyon, cila ve test işlerinde önce `skillsMap.md`'deki ilgili skill'in `SKILL.md` dosyasını oku.
- **Canlıya Geçiş Zorunluluğu:** Production/deploy/güvenlik içeren her işte `production-rules/` altındaki 3 dosyaya (`securityRules.md`, `deployRules.md`, `webQualityRules.md`) ve `preLaunchTests.md` testlerine uy.
- **Yeni Güvenlik/DB/Auth İşi:** Geliştirme anında bile `securityRules.md` #1–#24 kurallarını ihlal eden kod yazma.
