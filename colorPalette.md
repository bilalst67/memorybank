# Renk Paleti (Color Palette)

> **Kullanım:** Kod içinde doğrudan `#HEX` yazmak (hard-coding) yasaktır. Önce bu dosyayı ilgili tasarım skill'leriyle doldur, ardından CSS değişkenleri / Tailwind tema token'larına aktar.

## 1. Ana Renk Rolleri

- **Ana Renk (Primary):** `#HEX` — (Kullanım alanı: Ana butonlar, başlık vurguları, aktif durumlar)
- **İkincil Renk (Secondary):** `#HEX` — (Kullanım alanı: Destekleyici öğeler, ikincil butonlar, rozetler)
- **Vurgu Rengi (Accent):** `#HEX` — (Kullanım alanı: Çağrı/CTA butonları, dikkat çekilecek yerler)
- **Arka Plan Renkleri (Background / Surface):**
  - `#HEX` — Ana zemin (`--color-bg`)
  - `#HEX` — Kart / Bölüm zemini (`--color-surface`)
  - `#HEX` — Yükseltilmiş yüzey / Modal / Dropdown (`--color-surface-elevated`)
- **Metin Renkleri (Text):**
  - `#HEX` — Ana metin (`--color-text-primary`)
  - `#HEX` — Yardımcı / soluk metin (`--color-text-muted`)
  - `#HEX` — Koyu/Primary zemin üstü ters metin (`--color-text-inverse`)

## 2. Durum ve Yapı Renkleri (Semantic)

| Rol | Token | HEX | Kullanım Alanı |
| :--- | :--- | :--- | :--- |
| **Border / Divider** | `--color-border` | `#HEX` | İnce çizgi, kart çerçevesi, input sınırı |
| **Focus Ring** | `--color-focus` | `#HEX` | Klavye odak halkası (`outline`) |
| **Success** | `--color-success` | `#HEX` | Başarı mesajı, onay durumu |
| **Warning** | `--color-warning` | `#HEX` | Uyarı bandı, dikkat durumu |
| **Error / Danger** | `--color-error` | `#HEX` | Form hatası, silme/tehlikeli aksiyon |
| **Info** | `--color-info` | `#HEX` | Bilgilendirme kutusu |

> **Opsiyonel Koyu Tema (Dark Mode):** Proje dark mode destekliyorsa her token için açık/koyu karşılığı ayrı tanımlanır; tersine çevirme (invert) yapılmaz, kontrast tekrar doğrulanır.

## 3. CSS Variable / Theme Token Şablonu

```css
:root {
  --color-primary: #000000;        /* [Güncelle] */
  --color-secondary: #000000;      /* [Güncelle] */
  --color-accent: #000000;         /* [Güncelle] */
  --color-bg: #ffffff;             /* [Güncelle] */
  --color-surface: #f8f9fa;        /* [Güncelle] */
  --color-text-primary: #111827;   /* [Güncelle] */
  --color-text-muted: #4b5563;     /* [Güncelle] */
  --color-border: #e5e7eb;         /* [Güncelle] */
  --color-focus: #000000;          /* [Güncelle] */
  --color-success: #15803d;        /* [Güncelle] */
  --color-warning: #b45309;        /* [Güncelle] */
  --color-error: #b91c1c;          /* [Güncelle] */
  --color-info: #1d4ed8;           /* [Güncelle] */
}
```

## 4. Kontrast ve Erişilebilirlik Kuralları (WCAG 2.1 AA)

- Normal gövde metni (`< 18px`): En az **`4.5:1`** kontrast oranı.
- Büyük metin (`>= 24px` veya bold `>= 19px`) ve UI sınırları/ikonlar: En az **`3:1`**.
- Anlam aktarmada **tek başına renk kullanma**; hata/başarı durumlarında ikon ve metin eşlik etmelidir.

| Çift (Ön Plan / Arka Plan) | Hedef Oran | Ölçülen Oran | Durum |
| :--- | :--- | :--- | :--- |
| `text-primary` / `bg` | `>= 4.5:1` | `[Ölçülecek]` | `- [ ]` |
| `text-muted` / `bg` | `>= 4.5:1` | `[Ölçülecek]` | `- [ ]` |
| `text-inverse` / `primary` | `>= 4.5:1` | `[Ölçülecek]` | `- [ ]` |
| `text-inverse` / `accent` | `>= 4.5:1` | `[Ölçülecek]` | `- [ ]` |

## 5. Zorunlu Skill Akışı (Renk Kararı & Revizyon)

Renk paleti üretirken, seçerken veya denetlerken `skillsMap.md` uyarınca şu skill'lerin `SKILL.md` dosyalarını oku:
- **`hallmark`:** Yeni web sitesi için markaya özgü, şablondan uzak palet yönü belirlerken.
- **`frontend-design`:** Estetik yön ve bilinçli kontrast/ton dengesi kurarken.
- **`impeccable`:** Renk hiyerarşisi, erişilebilirlik ve tasarım token tutarlılığını denetlerken.
- **`theme-factory`:** Hızlı hazır tema paleti başlangıcı veya sunum/doküman varyasyonu gerekirse.
- **`unslop`:** AI şablonu gibi duran renkleri engellemek için zorunlu filtre (rastgele mor/mavi gradient, neon glow, aşırı doygun kart kenarlıkları, gradient metin **yasaktır**).
