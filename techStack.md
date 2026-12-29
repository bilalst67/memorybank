# Teknik Bilgiler (Tech Stack)

> **Kullanım:** Proje kurulmadan önce teknolojileri, klasör ağacını ve performans hedeflerini burada sabitle. Gerçek `.env` değerlerini **asla** bu dosyaya yazma.

## 1. Kullanılan Araçlar / Teknolojiler

| Katman | Seçilen Teknoloji / Araç | Sürüm / Not |
| :--- | :--- | :--- |
| **Frontend Framework** | `[Örn: Next.js / React + Vite / Astro]` | `[Doldurulacak]` |
| **Dil** | `[Örn: TypeScript (strict: true)]` | `[Doldurulacak]` |
| **Styling / UI** | `[Örn: Tailwind CSS / CSS Modules]` | `[Token tabanlı]` |
| **Animasyon** | `[Örn: CSS Transitions / Framer Motion]` | `[GPU-composite]` |
| **State & Veri Çekme** | `[Örn: React Query / Zustand / Context]` | `[Minimal]` |
| **Backend / API** | `[Örn: Route Handlers / Node / Fastify / Supabase]` | `[Doldurulacak]` |
| **Veritabanı / ORM** | `[Örn: PostgreSQL + Prisma / Drizzle]` | `[Parametreli sorgu]` |
| **Kimlik Doğrulama** | `[Örn: Auth.js / Supabase Auth / Clerk]` | `[Varsa zorunlu]` |
| **Doğrulama (Schema)** | `[Örn: Zod / Valibot]` | `[İstemci + Sunucu]` |
| **Test Araçları** | `[Örn: Vitest/Jest + Playwright]` | `[preLaunchTests.md]` |
| **Hosting / CI-CD** | `[Örn: Vercel / Cloudflare / Docker + GH Actions]` | `[Otomatik preview]` |
| **İzleme / Hata Takibi** | `[Örn: Sentry + Uptime Monitor]` | `[Maskeli log]` |

## 2. Klasör / Dosya Yapısı (Clean Architecture Şablonu)

Her dosya **200 satırdan az** tutulur; sorumluluk katmanları karıştırılmaz (`rule.md` #2, #3):

```text
src/
├── app/ (veya pages/)      # Rotalar, layout, metadata, ince sayfa kabukları
├── components/
│   ├── ui/                 # Atomik, tekrar kullanılabilir tasarım sistemi bileşenleri
│   └── sections/           # Sayfa bölümleri (Hero, Features, Footer vb.)
├── application/            # Use-case'ler, iş akışları, özel hook'lar
├── domain/                 # Saf iş kuralları, tip/interface tanımları, sabitler, şemalar
├── infrastructure/         # API client, DB erişimi, auth adaptörü, dış servisler
├── styles/                 # Design token CSS değişkenleri ve global stiller
└── lib/                    # Saf yardımcı fonksiyonlar (format, sanitize vb.)
tests/
├── unit/                   # Birim ve şema testleri
└── e2e/                    # Playwright kullanıcı akışı ve stres testleri
```

## 3. Kısıtlamalar / Performans Hedefleri

- **Core Web Vitals (Mobil & Masaüstü):**
  - `LCP` (Largest Contentful Paint): `< 2.5s`
  - `INP` (Interaction to Next Paint): `< 200ms`
  - `CLS` (Cumulative Layout Shift): `< 0.1` (`fix-layout-shift` ile doğrulanır)
- **Lighthouse Hedefi:** Performance `>= 90`, Accessibility `>= 95`, Best Practices `>= 95`, SEO `>= 95`.
- **Kaynak Bütçesi:** İlk yükleme JS `< 150 KB` (gzip hedefi), optimize görseller (`WebP/AVIF`), en fazla `2` font ailesi.
- **Responsive & Tarayıcı Desteği:** `320px – 1920px` taşmasız; son 2 sürüm Chrome, Safari, Edge, Firefox + iOS Safari & Android Chrome.
- **Kod Sınırı:** Tüm kaynak ve `.md` dosyaları `< 200` satır; TypeScript `any` yasağı.
- **Paket Hijyeni:** Her yeni bağımlılık öncesi boyut ve güvenlik (`npm audit`) kontrolü; UI/motion/chart/state/stil kütüphanesi seçerken `pick-ui-library` *(manuel)*, `@astryxdesign` tasarım sistemi kullanılıyorsa `astryx`, Node/Express/Prisma/Zod backend yapısında `backend-dev-guidelines` rehberine bak.

## 4. Ortam Değişkenleri (`.env.example`) Envanteri

> Güvenlik kuralı (`production-rules/securityRules.md` #1, #2): Burada **yalnızca anahtar adları** listelenir. Gizli anahtarlar asla `NEXT_PUBLIC_`/`VITE_` önekiyle istemciye açılmaz.

```text
# Sunucu (Gizli — İstemciye Sızdırılmaz)
DATABASE_URL=
AUTH_SECRET=
API_PRIVATE_KEY=
ALLOWED_ORIGINS=

# İstemci (Sadece Herkese Açık Değerler)
NEXT_PUBLIC_SITE_URL=
```

## 5. İlgili Komutlar (Proje Kurulunca Doldur)

- **Geliştirme:** `[npm run dev]`
- **Lint & Tip Kontrol:** `[npm run lint && npm run typecheck]`
- **Unit & E2E Test:** `[npm run test && npm run test:e2e]`
- **Production Build:** `[npm run build]`
- **Güvenlik Taraması:** `[npm audit && gitleaks detect]`
