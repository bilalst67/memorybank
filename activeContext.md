# Güncel Durum ve Alınan Kararlar (Active Context)

> **Kullanım:** Bu dosya projenin canlı hafızasıdır. Her oturum başında okunur, her anlamlı görev veya karar sonunda güncellenir. Dosya 200 satıra yaklaşırsa eski tamamlanan maddeleri tek satırlık özetlere indirge.

## 1. Aktif Odak

- **Şu Anki Hedef:** `[Doldurulacak — Örn: Ana sayfa iskeleti ve design token kurulumu]`
- **Aktif Faz:** `[Planlama / Tasarım / Geliştirme / Test / Canlı Öncesi / Yayında]`
- **İlgili Dosyalar:** `[Üzerinde çalışılan dosya yolları]`

## 2. Tamamlananlar

- [ ] Proje bilgileri (`projectBrief.md`) dolduruldu.
- [ ] Referans tercihi belirlendi (`references.md` — referanslı veya referanssız).
- [ ] Teknoloji yığını ve klasör yapısı (`techStack.md`) netleştirildi.
- [ ] Renk paleti (`colorPalette.md`) ilgili tasarım skill'leriyle oluşturuldu.
- [ ] Tipografi sistemi (`tipography.md`) ve font performans ayarları belirlendi.
- [ ] Tasarım sistemi (`designSystem.md`) ve içerik/SEO planı (`contentAndSeo.md`) dolduruldu.
- [ ] `.gitignore` ve `.env.example` proje kökünde doğrulandı (gerçek secret yok).
- [ ] `[Yeni tamamlanan maddeleri buraya ekle]`

## 3. Sıradaki Adımlar

- [ ] `[Öncelik 1 — Yapılacak iş]`
- [ ] `[Öncelik 2 — Yapılacak iş]`
- [ ] `[Canlı öncesi preLaunchTests.md ve production-rules/ kontrolünü çalıştır]`

## 4. Son Değişiklikler / Kararlar

| Tarih | Karar / Değişiklik | Gerekçe / Etkilenen Alan |
| :--- | :--- | :--- |
| `2026-12-29` | `meta/astryx@astryx` ve `sickn33/agentic-awesome-skills@backend-dev-guidelines` global olarak kuruldu; envanter **35 aktif + 1 manuel = 36 skill** olarak güncellendi. | `skillsMap.md`, `AGENTS.md`, `rule.md`, `techStack.md`, `designSystem.md`, `securityRules.md` |
| `2026-12-29` | Skill envanteri 30'dan 34'e (33 aktif + 1 manuel `pick-ui-library`) güncellendi; `copy-editing`, `seo-audit`, `ai-seo` ve `pick-ui-library` ilgili Memory Bank dosyalarına bağlandı. | `skillsMap.md`, `AGENTS.md`, `contentAndSeo.md`, `techStack.md`, `preLaunchTests.md`, `webQualityRules.md`, `README.md`, `rule.md` |
| `YYYY-AA-GG` | `[Örn: TypeScript strict + Tailwind token yapısı seçildi]` | `[Bakım kolaylığı ve tip güvenliği]` |
| `YYYY-AA-GG` | `[Yeni kararları en üste ekle]` | `[Gerekçe]` |

## 5. Açık Sorular / Engelleyiciler (Blockers)

- `[Netleştirilmesi gereken karar, eksik içerik, API erişimi veya teknik risk]`

## 6. Oturum Protokolü

1. **Başlangıç:** `AGENTS.md` → `activeContext.md` → `rule.md` sırasıyla oku.
2. **İlerleme:** Mimari, tasarım veya güvenlik kararı değiştiğinde ilgili dosyayla birlikte bu tabloyu da güncelle.
3. **Kapanış:** Tamamlanan maddeleri işaretle, bir sonraki oturumun ilk adımını net yaz.
4. **Boyut Kontrolü:** Bu dosya da dahil tüm `.md` dosyaları `< 200` satır kalmalıdır.
