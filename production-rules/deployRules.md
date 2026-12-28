# Canlı Dağıtım ve Operasyon Kuralları (Production Deploy Rules)

> **Kapsam:** Bu dosya `production-rules/` dizininin operasyon ve canlıya çıkış kapısı kurallarını (#25–#28) içerir. Güvenlik için `securityRules.md`, web kalitesi için `webQualityRules.md` ile birlikte uygulanır.

## Operasyon ve Dağıtım Kuralları (25–28)

### 25. Otomatik Yedekleme (Backup) & Geri Dönüş (Rollback) Planı
- Veritabanı için otomatik günlük yedekleme ve saklama süresi (retention) tanımlanır.
- Yedeğin gerçekten geri yüklenebildiği (restore testi) canlı öncesinde en az bir kez doğrulanır.
- Her deploy için tek adımda önceki kararlı sürüme dönüş (*rollback*) yöntemi yazılı ve hazır olur.

### 26. Hata İzleme, Maskeli Loglama & Uptime Monitoring
- Merkezi hata izleme (örn. Sentry) hem frontend hem backend için aktiftir.
- `/health` (veya readiness) ucu ve harici uptime izleme + alarm (e-posta/Slack) kuruludur.
- Loglarda şifre, token, API anahtarı, kart bilgisi ve kişisel veri (PII) **maskelenir**; düz metin loglanmaz.

### 27. Özel Hata Sayfaları & Error Boundary
- Markaya uygun özel `404` (Bulunamadı) ve `500` (Sunucu Hatası) sayfaları hazırdır.
- React/UI Error Boundary ile tekil bileşen hatasının tüm sayfayı çökertmesi engellenir.
- Hata ekranlarında kullanıcıya yalnızca sade açıklama ve geri dönüş yolu gösterilir; teknik stack trace sızdırılmaz.

### 28. CI/CD, Sıfır Kesintili Dağıtım & DB Migration Güvenliği
- `lint` + `typecheck` + `build` + `preLaunchTests.md` otomatik olarak geçmeden `main`/production deploy yapılmaz.
- Preview / Staging ortamında son kontrol yapılmadan production'a çıkılmaz.
- Veritabanı migration'ları geriye uyumlu (expand → migrate → contract) tasarlanır; yıkıcı (`DROP`) değişiklikler yedek alınmadan çalıştırılmaz.
- Üretim ortamında `.env` değerleri staging/local değerlerinden tamamen ayrıdır.

## Canlıya Çıkış Kapısı (Go-Live Sign-Off)

Hiçbir web sitesi veya güncelleme aşağıdaki tüm kutular işaretlenmeden "canlıya hazır" ilan edilmez:

- [ ] **Testler:** `preLaunchTests.md` tüm katmanlarda yeşil geçti.
- [ ] **Güvenlik:** `production-rules/securityRules.md` (#1–#24) tam denetimden geçti.
- [ ] **Dağıtım:** `production-rules/deployRules.md` (#25–#28) yedek, izleme, hata sayfaları ve rollback hazır.
- [ ] **Web Kalitesi:** `production-rules/webQualityRules.md` (#29–#32) Core Web Vitals, SEO, a11y ve KVKK doğrulandı.
- [ ] **DNS / Domain:** Doğru domain, `www` ↔ apex yönlendirmesi ve SSL sertifikası doğrulandı.
- [ ] **Smoke Test (Deploy Sonrası):** Canlı URL'de ana sayfa, kritik form, 404 ve console error kontrolü yapıldı.
- [ ] **Hafıza Güncellemesi:** Yayın tarihi, sürüm ve kalan takip işleri `activeContext.md` içine işlendi.
