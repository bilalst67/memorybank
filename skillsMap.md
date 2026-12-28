# Skill Haritası (Skills Map)

> **Bağlayıcı Kural:** Aşağıdaki görevlerden biri geldiğinde Antigravity uygulamaya geçmeden önce ilgili skill'in `SKILL.md` dosyasını mutlaka okur. Bu dosya şu an sistemde aktif **30 skill**'in tamamını ve kullanım yerlerini listeler.

## 1. Görev → Skill → Memory Bank Karar Matrisi

| Görev / İhtiyaç | Kullanılacak Skill(ler) | İlgili Memory Bank Dosyası |
| :--- | :--- | :--- |
| Sıfırdan web sitesi / yeni sayfa tasarımı | `hallmark`, `frontend-design` | `projectBrief.md`, `references.md`, `colorPalette.md`, `tipography.md` |
| Renk paleti oluşturma / revize etme | `hallmark`, `frontend-design`, `impeccable`, `theme-factory` | `colorPalette.md` |
| Tipografi eşleştirme & ölçek belirleme | `hallmark`, `frontend-design`, `impeccable` | `tipography.md` |
| AI şablonu ("vibecoded") görünümü temizleme | `unslop` | `colorPalette.md`, `tipography.md`, `rule.md` |
| UX/UI inceleme, hiyerarşi, responsive, erişilebilirlik | `impeccable` | `rule.md`, `designSystem.md`, `contentAndSeo.md`, `preLaunchTests.md`, `webQualityRules.md` |
| Hover/press/popover/tooltip mikro etkileşimleri | `emil-design-eng` | `rule.md`, `designSystem.md` |
| Sıfırdan tekil animasyon / geçiş yazma | `animate` | `rule.md`, `designSystem.md` |
| Stagger, hero girişi, çoklu öğe koreografisi | `choreograph` | `rule.md`, `designSystem.md` |
| Takılma / 60fps / GPU-composite optimizasyonu | `animation-performance` | `rule.md`, `designSystem.md`, `preLaunchTests.md`, `webQualityRules.md` |
| "Nereler animasyon kazanmalı?" taraması | `find-animation-opportunities` | `activeContext.md` |
| Mevcut animasyon kodunu denetleme / yol haritası | `improve-animations` | `preLaunchTests.md` |
| Etkileşimli HTML widget / diyagram üretimi | `generative_ui` | Prototipleme / raporlama |
| Playwright E2E, konsol/ağ ve ekran görüntüsü testi | `webapp-testing` | `preLaunchTests.md` |
| En kötü durum veriyle UI stres testi | `break-ui` | `preLaunchTests.md`, `webQualityRules.md` |
| Yavaş ağda CLS / ekran sıçraması düzeltme | `fix-layout-shift` | `tipography.md`, `preLaunchTests.md`, `webQualityRules.md` |
| Antigravity kural/skill/hook/MCP yapılandırması | `agy-customizations` | `AGENTS.md`, `rule.md` |

## 2. Aktif 30 Skill Tam Envanteri

### A. Tasarım ve UI (7 Skill)
- **`hallmark`:** Sıfırdan, şablon gibi durmayan özgün web sitesi ve sayfa tasarımı.
- **`frontend-design`:** Özgün görsel yön, tipografi ve bilinçli tasarım kararları.
- **`impeccable`:** UX/UI denetimi, hiyerarşi, layout, tipografi, renk, erişilebilirlik, responsive ve token rehberi.
- **`unslop`:** AI-kalıbı arayüzleri (mor gradient, glow, tracked uppercase, emoji etiket vb.) profesyonel tasarıma çevirme.
- **`emil-design-eng`:** Mikro etkileşimler, hover/press, popover/tooltip zamanlaması ve UI cilası.
- **`theme-factory`:** Landing page, sunum ve dokümanlar için hazır veya özel renk/font temaları.
- **`generative_ui`:** Sohbet içinde veya artifact olarak etkileşimli HTML widget ve görselleştirmeler.

### B. Animasyon ve Hareket (5 Skill)
- **`animate`:** Sıfırdan animasyon/geçiş tasarımı (amaç, özellik, eğri, süre, kesilme ve çıkış).
- **`choreograph`:** Birden fazla hareketli öğeyi (stagger, hero girişi, görünüm değişimi) tek akışta senkronize etme.
- **`animation-performance`:** 60fps bütçesi, composite-only özellikler ve takılma/jank giderme.
- **`find-animation-opportunities`:** Kod tabanında animasyon gerektiren ve sabit kalması gereken yerleri bulma (salt okunur).
- **`improve-animations`:** Mevcut animasyon kodlarını denetleyip öncelikli iyileştirme planları çıkarma (salt okunur).

### C. Test ve Canlı Öncesi Kalite (3 Skill)
- **`webapp-testing`:** Playwright ile yerel web uygulamasını test etme, ekran görüntüsü ve log kontrolü.
- **`break-ui`:** Uzun metin, boş liste, eksik alan, dev sayı ve emoji gibi en kötü durum verilerle stres testi.
- **`fix-layout-shift`:** Yavaş bağlantıda mobil/masaüstü CLS (ekran sıçraması) tespiti ve kalıcı düzeltme.

### D. Antigravity Sistem, Eklenti ve Orkestrasyon (14 Skill)
- **`agy-customizations`:** `AGENTS.md`/`GEMINI.md`, skill, rule, plugin, hook ve MCP keşif/öncelik rehberi.
- **`antigravity-guide`:** Antigravity özellikleri, modeller, planlar ve CLI rehberi.
- **`run-workflow`:** Çoklu ajan Python iş akışı orkestrasyonu (paralel tarama/test fan-out).
- **`automation`:** Zamanlanmış/tekrarlayan arka plan görevleri (cron/timer) kurma ve sorun giderme.
- **`plugin`:** Skill, rule, agent ve MCP yapılarını eklenti olarak paketleme ve yönetme.
- **`mcp-app-development`:** Etkileşimli UI sunan MCP App geliştirme, temalama ve paketleme.
- **`theme`:** Antigravity IDE/uygulama arayüz teması özelleştirme.
- **`conversations`:** Yerel Antigravity konuşmalarını programatik yönetme.
- **`ui-plugin-navigation`:** Görevle ilgili UI eklenti panellerini keşfetme ve açma kısayolu sunma.
- **`find-skills`:** Yeni ajan skilleri arama ve kurma.
- **`migrate-agent-settings`:** Cursor/Claude Code/Codex/Gemini CLI ayarlarını Antigravity eklentisine taşıma.
- **`migrate-workflows`:** Eski workflow dosyalarını modern `SKILL.md` yapısına taşıma.
- **`swarm_pane`:** Yalnızca `/swarm` oturum koordinatörünün UI özet paneli rehberi.
- **`swarm_monitor`:** Yalnızca `/swarm` izleme çalışanının (monitor) takılma kontrolü rehberi.

### E. Harici Entegrasyon (1 Skill)
- **`gdrive`:** Google Drive dosya/klasör arama, indirme, yükleme, yorum ve paylaşım yönetimi.
