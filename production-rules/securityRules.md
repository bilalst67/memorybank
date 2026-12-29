# Canlı Güvenlik Kuralları (Production Security Rules)

> **Bağlayıcı İlke:** Bu dosyadaki **24 kuralın tamamı** canlıya çıkış öncesi zorunludur. #1–#18 kullanıcının temel zorunlu kuralları, #19–#24 web uygulamaları için eklenen tamamlayıcı güvenlik kurallarıdır. Backend API/Express/Prisma/Zod kodlamasında `backend-dev-guidelines` skill'i ile birlikte uygulanır.

## A. Temel Güvenlik Kuralları (1–18)

1. **Hide API Keys (API Anahtarlarını Gizle):** Gizli API anahtarları asla frontend koduna, istemci paketine (`NEXT_PUBLIC_`, `VITE_` vb.) veya repoya konmaz. Tüm gizli servis çağrıları sunucu/proxy katmanından yapılır.
2. **Check Env Vars (Ortam Değişkenlerini Kontrol Et):** Tüm ortam değişkenleri uygulama açılışında şema (örn. Zod) ile doğrulanır; eksik/hatalıysa başlatma durdurulur. `.env` dosyaları `.gitignore`'dadır, yalnızca `.env.example` paylaşılır.
3. **Secure Admin Routes (Admin Rotalarını Koru):** Tüm admin sayfa ve API rotaları hem middleware hem endpoint seviyesinde rol/yetki doğrulamasıyla korunur. Varsayılan admin şifresi ve "gizli URL = güvenlik" yaklaşımı yasaktır.
4. **Add Authentication (Kimlik Doğrulama Ekle):** Oturum gerektiren tüm sayfa ve uçlar varsayılan kapalı (*deny-by-default*) tasarlanır; token/oturum süresi ve çıkışta iptal (invalidation) uygulanır.
5. **Own Data Only (Sadece Kendi Verisi — IDOR/BOLA Koruması):** Her okuma, güncelleme ve silme sorgusu oturumdaki `userId`/sahiplik koşuluyla sınırlandırılır. Kullanıcı ID değiştirerek başkasının kaydına erişemez.
6. **Sanitize Forms (Formları Temizle ve Doğrula):** Tüm form girdileri istemci ve sunucuda tip, format, uzunluk ve karakter açısından temizlenir/normalize edilir.
7. **Protect Against XSS (XSS Koruması):** Ham HTML basma (`dangerouslySetInnerHTML`, `innerHTML`, `v-html`) yasaktır. Zorunluysa whitelist tabanlı sanitizer (örn. DOMPurify) ve sıkı CSP kullanılır.
8. **Add Rate Limiting (İstek Sınırlaması Ekle):** Login, kayıt, şifre sıfırlama, iletişim/form gönderimi ve public API uçlarında IP/kullanıcı bazlı rate limit (`429 Too Many Requests`) uygulanır.
9. **Check CORS (CORS Ayarlarını Kontrol Et):** Canlıda wildcard (`*`) yasaktır (özellikle `credentials: true` ile). Yalnızca izinli production origin'leri, HTTP metodları ve başlıkları tanımlanır.
10. **Security Headers (Güvenlik Başlıkları):** Her yanıtta şu başlıklar aktiftir: `Content-Security-Policy`, `Strict-Transport-Security`, `X-Frame-Options` (veya CSP `frame-ancestors`), `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy`.
11. **Disable Debug Mode (Debug Modunu Kapat):** `NODE_ENV=production`; debug bayrakları, dev toolbar'lar, verbose loglar ve kullanıcıya dönen detaylı stack trace tamamen kapatılır.
12. **Update Dependencies (Bağımlılıkları Güncelle):** Kullanılan tüm paketler güncel tutulur; canlı öncesi `npm audit` (veya eşdeğeri) çalıştırılıp kritik/yüksek CVE açıkları kapatılır, lockfile commit edilir.
13. **Remove Extras (Fazlalıkları Temizle):** Kullanılmayan paketler, test/demo hesapları, örnek/geçici endpoint'ler, ölü kod ve `console.log` çıktıları canlı paketinden çıkarılır.
14. **Check Exposed Files (Açıkta Kalan Dosyaları Kontrol Et):** `.env`, `.git`, yedek (`.sql`, `.bak`, `.zip`), production source map'leri ve dizin listeleme (directory listing) dış erişime kapalıdır (`403`/`404`).
15. **Secure the Database (Veritabanını Güvenceye Al):** Parametreli sorgu/ORM zorunludur (SQL/NoSQL injection önleme). En az yetkili DB kullanıcısı, TLS bağlantı ve dış ağa kapalı erişim (firewall/allowlist) uygulanır.
16. **Hash Passwords (Şifreleri Hash'le):** Şifreler asla düz metin, MD5 veya SHA1 ile saklanmaz; `Argon2id` veya uygun cost faktörlü `bcrypt`/`scrypt` ile tuzlanarak (salt) hash'lenir.
17. **Scan Git Secrets (Git Gizli Anahtar Taraması):** Commit ve canlı öncesi tüm geçmişte secret taraması (`gitleaks` / `trufflehog`) yapılır. Sızan anahtar tespit edilirse derhal iptal edilip yenilenir (rotate).
18. **Full Security Audit (Tam Güvenlik Denetimi):** Canlıya çıkıştan hemen önce #1–#24 arası tüm kurallar tek tek test edilip kanıtlarıyla doğrulanır.

## B. Eklenen Tamamlayıcı Güvenlik Kuralları (19–24)

19. **CSRF & Güvenli Cookie/Session:** Oturum cookie'lerinde `HttpOnly`, `Secure` ve `SameSite=Lax/Strict` bayrakları zorunludur. Durum değiştiren isteklerde CSRF koruması ve kısa ömürlü token/rotation uygulanır.
20. **HTTPS & SSL/TLS Zorunluluğu:** Tüm HTTP trafiği `301` ile HTTPS'e yönlendirilir; geçerli SSL sertifikası, TLS 1.2+ ve otomatik yenileme aktiftir.
21. **Dosya Yükleme Güvenliği (Varsa):** Boyut limiti, MIME + magic-byte doğrulaması, rastgele dosya adı, çalıştırılabilir dosya (`.php`, `.js`, `.svg` script vb.) yasağı ve ayrı storage/CDN kullanımı zorunludur.
22. **SSRF & Open Redirect Koruması:** Kullanıcı kaynaklı URL getirme ve yönlendirmelerde yalnızca allowlist domain/path kabul edilir; iç ağ IP'leri (`localhost`, `169.254.x.x`) engellenir.
23. **Server-Side İş Mantığı Doğrulaması:** Fiyat, indirim, stok, rol ve yetki hesapları asla sadece frontend'e bırakılmaz; her kritik işlem backend'de yeniden doğrulanır.
24. **Ödeme & Webhook İmza Doğrulaması (Varsa):** Webhook istekleri kriptografik imza ve timestamp ile doğrulanır, tekrarlı işlem için `idempotency key` kullanılır; kart verisi sunucuda tutulmaz (PCI uyumlu sağlayıcı).

## C. Hızlı Denetim Checklist

- [ ] #1–#6 (Gizli anahtar, env, admin, auth, IDOR, form sanitizasyonu) doğrulandı.
- [ ] #7–#12 (XSS, rate limit, CORS, headers, debug kapalı, bağımlılıklar güncel) doğrulandı.
- [ ] #13–#18 (Fazlalık temizliği, açık dosya yok, DB güvenli, password hash, secret scan, full audit) doğrulandı.
- [ ] #19–#24 (Cookie/CSRF, HTTPS, upload, SSRF/redirect, server-side doğrulama, webhook) doğrulandı.
