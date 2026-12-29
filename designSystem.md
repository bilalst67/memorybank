# Tasarım Sistemi & Hareket Token'ları (Design System)

> **Kullanım:** Renk ([colorPalette.md](colorPalette.md)) ve tipografi ([tipography.md](tipography.md)) dışında sayfalar arası tutarlılığı sağlayan boşluk, radius, gölge, breakpoint ve animasyon değerleri burada sabitlenir. Hard-coded piksel/süre yerine token kullan.

## 1. Boşluk Ölçeği (Spacing Scale — `4px/8px` Tabanlı)

| Token | Değer | Kullanım Alanı |
| :--- | :--- | :--- |
| `--space-1` | `4px` (`0.25rem`) | İkon–metin arası, mikro ayar |
| `--space-2` | `8px` (`0.5rem`) | Kompakt eleman aralığı, etiket içi |
| `--space-3` | `12px` (`0.75rem`) | Form elemanı içi, küçük grup |
| `--space-4` | `16px` (`1rem`) | Varsayılan bileşen içi boşluk (`gap`/`padding`) |
| `--space-6` | `24px` (`1.5rem`) | Kart içi padding, grid aralığı |
| `--space-8` | `32px` (`2rem`) | Bölüm alt grupları |
| `--space-12` | `48px` (`3rem`) | Mobil bölüm dikey boşluğu |
| `--space-20` | `80px` (`5rem`) | Masaüstü bölüm dikey boşluğu |

- **Container Max-Width:** `[Doldurulacak — Örn: 1200px / 1280px]`, yatay kenar boşluğu mobilde `16px`, masaüstünde `24–32px`.

## 2. Köşe Yuvarlaklığı (Radius) ve Gölge (Elevation)

| Kategori | Token | Değer | Kullanım |
| :--- | :--- | :--- | :--- |
| **Radius** | `--radius-sm` | `[6px]` | Input, rozet, küçük buton |
| **Radius** | `--radius-md` | `[10px]` | Kart, buton, dropdown |
| **Radius** | `--radius-lg` | `[16px]` | Modal, büyük bölüm kartı |
| **Radius** | `--radius-full` | `9999px` | Pill etiket, avatar |
| **Shadow** | `--shadow-sm` | `0 1px 2px rgb(0 0 0 / 0.06)` | Hafif yükselti, input |
| **Shadow** | `--shadow-md` | `0 8px 24px rgb(0 0 0 / 0.08)` | Dropdown, popover, hover kart |
| **Shadow** | `--shadow-lg` | `0 16px 48px rgb(0 0 0 / 0.12)` | Modal, drawer |

> **Not:** Gereksiz neon glow veya kalın renkli gölge kullanma (`unslop`).

## 3. Responsive Breakpoints

| İsim | Genişlik | Yerleşim Hedefi |
| :--- | :--- | :--- |
| `xs` | `320px+` | En dar mobil — yatay taşma yok |
| `sm` | `640px+` | Büyük mobil / küçük yatay görünüm |
| `md` | `768px+` | Tablet (2 sütun grid, navigasyon geçişi) |
| `lg` | `1024px+` | Masaüstü (tam navigasyon, 3–4 sütun) |
| `xl` | `1280px+` | Geniş masaüstü (container sabitlenir) |
| `2xl` | `1536px+` | Çok geniş ekran (`1920px`'e kadar dengeli) |

## 4. Etkileşim Durumları (Interactive States)

Her etkileşimli bileşende (`button`, `link`, `input`, `card`) şu 5 durum tanımlı olmalıdır:
- **`hover`:** İnce kontrast/ton veya mikro `transform` değişimi (dokunmatikte sorunsuz).
- **`focus-visible`:** Net ve yüksek kontrastlı odak halkası (`--color-focus`).
- **`active` / press:** Hafif basılma hissi (`scale(0.98)` veya ton koyulaşması).
- **`disabled`:** Düşük opaklık, `cursor: not-allowed`, tıklanamaz (`aria-disabled`).
- **`loading`:** Sabit boyut (CLS yok), spinner/skeleton, çift gönderim engeli.

## 5. Hareket ve Animasyon Token'ları

- **Hareket Yoğunluğu:** `[Doldurulacak — Sade / Dengeli / İfade Gücü Yüksek]`
- **Süreler:** `--duration-fast: 150ms` (hover/press), `--duration-base: 240ms` (modal/dropdown/geçiş), `--duration-slow: 420ms` (hero/bölüm girişi).
- **Eğriler (Easing):** `--ease-out: cubic-bezier(0.22, 1, 0.36, 1)` (giriş/yerleşme), `--ease-in-out: cubic-bezier(0.65, 0, 0.35, 1)` (durum geçişi).
- **Performans Kuralı:** Yalnızca GPU-composite özellikler (`transform`, `opacity`) animasyonlanır; `width`, `height`, `top`, `left`, `margin` animasyonlanmaz.
- **Erişilebilirlik:** `@media (prefers-reduced-motion: reduce)` ile hareketler kapatılır veya anlık geçişe indirgenir.

## 6. Zorunlu Skill Akışı

- **`emil-design-eng`:** Hover, press, popover/tooltip zamanlaması ve UI mikro cilasında.
- **`animate`:** Tekil animasyon veya geçiş tasarlanırken.
- **`choreograph`:** Hero girişi, stagger liste ve çoklu öğe geçişlerini senkronize ederken.
- **`animation-performance`:** 60fps ve composite-only denetiminde.
- **`astryx`:** `@astryxdesign` kullanan projelerde şablon-önce (`astryx build`/`template`/`component`) bileşen ve token akışında.
- **`impeccable` & `unslop`:** Görsel ritim, boşluk tutarlılığı ve şablon-dışı kalite kontrolünde.
