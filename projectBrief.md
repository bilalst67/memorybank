# Proje Bilgileri (Project Brief)

> **Kullanım:** Yeni bir web projesine başlamadan önce tüm `[Doldurulacak]` alanları doldur. Antigravity bu dosyayı kapsam, dil tonu, sayfa haritası ve tasarım yönü için tek kaynak olarak kullanır.

## 1. Temel Proje Kimliği

- **Proje Adı:** `[Doldurulacak — Örn: Nova Studio]`
- **Proje Amacı / Özeti:** `[Doldurulacak — 1-2 cümleyle bu proje ne çözüyor veya ne sunuyor?]`
- **Hedef Kitle:** `[Doldurulacak — Birincil ve ikincil kullanıcı profili, yaş/uzmanlık/cihaz alışkanlığı]`
- **Marka Sesi / Dil Tonu:** `[Doldurulacak — Örn: Kurumsal ve güven veren / samimi ve enerjik / sade ve teknik]`
- **Temel Çıktılar / Platformlar:** `[Doldurulacak — Örn: Kurumsal web sitesi, responsive mobil web, blog, admin paneli]`
- **Dil / Yerelleştirme:** `[Doldurulacak — Örn: TR (varsayılan), EN]`

## 2. Sayfa ve Akış Haritası (Web Odaklı)

| Sayfa / Rota | Amaç | Ana Aksiyon (CTA) | Auth Gerekli mi? |
| :--- | :--- | :--- | :--- |
| `/` (Ana Sayfa) | `[Değer önerisi ve ilk izlenim]` | `[Örn: Teklif Al / Başla]` | Hayır |
| `/hakkimizda` | `[Güven ve hikâye]` | `[İletişime Geç]` | Hayır |
| `/hizmetler` veya `/urunler` | `[Çözüm/ürün vitrini]` | `[Detay / Satın Al]` | Hayır |
| `/iletisim` | `[Form ve ulaşım kanalları]` | `[Form Gönder]` | Hayır |
| `/gizlilik`, `/kullanim-kosullari` | `[KVKK / GDPR yasal metinleri]` | `[-]` | Hayır |
| `/giris`, `/panel` (varsa) | `[Kullanıcı hesabı / yönetim]` | `[Giriş Yap / Kaydet]` | Evet |
| `/admin` (varsa) | `[İçerik/kullanıcı yönetimi]` | `[Yönet]` | Evet (Admin Rolü) |

> Not: Kimlik doğrulama ve admin rotaları varsa `production-rules/securityRules.md` (#3, #4, #5) kuralları baştan devreye alınır.

## 3. Kapsam ve Başarı Kriterleri

### Kapsam Dışı (Non-Goals)
- `[Doldurulacak — Bu sürümde kesinlikle yapılmayacak özellik 1]`
- `[Doldurulacak — Bu sürümde kesinlikle yapılmayacak özellik 2]`

### Başarı Kriterleri (KPI)
- **Kullanıcı / Dönüşüm Hedefi:** `[Örn: İletişim formu dönüşüm oranı >= %3]`
- **Teknik Hedef:** `[Core Web Vitals yeşil, preLaunchTests.md %100 geçti]`
- **Takvim / Teslim Hedefi:** `[Örn: MVP: YYYY-AA-GG | Canlı: YYYY-AA-GG]`

## 4. Referanslar ve Kısıtlar

- **Web Sitesi & Tasarım Referansları:** Detaylı referanslar, anti-referanslar ve referans verip vermeme tercihi [references.md](references.md) dosyasında tutulur.
- **Hukuki / Sektörel Kısıtlar:** `[Örn: KVKK aydınlatma metni, çerez onayı, erişilebilirlik AA]`

## 5. Bu Dosya İçin İlgili Skiller

`skillsMap.md` uyarınca bu dosya doldurulurken veya yorumlanırken:
- **`hallmark`:** Yeni web sitesi veya sayfa için şablon gibi durmayan özgün tasarım yönü çıkarırken.
- **`impeccable`:** Kullanıcı hiyerarşisi, UX metinleri (UX copy) ve sayfa yapısını keskinleştirirken.
- **`unslop`:** Mevcut brief/sayfa taslağındaki klişe AI kalıplarını temizlerken.
