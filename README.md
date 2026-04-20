# CS2 Free Daily Case Tracker — Product & Technical Design

Bu doküman, **CS2 ücretsiz günlük kasaları takip eden** ve kullanıcıları ilgili sitelere yönlendiren platform için profesyonel bir ürün + teknik tasarım planıdır.

## 1) Ürün Vizyonu

Amaç: Kullanıcıların her gün alabilecekleri ücretsiz CS2 kasalarını tek panelden görmesini, durumlarını takip etmesini, kaçırmamalarını ve güvenli şekilde ilgili platformlara yönlendirilmesini sağlamak.

### Hedef Kullanıcılar
- CS2 oyuncuları (günlük fırsat takibi)
- Güvenli ve sade deneyim isteyen kullanıcılar
- Yönetici/operasyon ekibi

### Başarı Metrikleri (KPI)
- Günlük aktif kullanıcı (DAU)
- Kullanıcı başına günlük kontrol edilen kasa sayısı
- Hatırlatma sonrası tıklama oranı
- Kasa tamamlama oranı (açıldı/açılmadı)
- 7/30 günlük geri dönüş oranı

---

## 2) Bilgi Mimarisi (Sayfalar)

## 2.1 Ana Sayfa (Public)
- Hero: “CS2 ücretsiz kasaları tek yerden takip et”
- Özellik kartları: günlük liste, hatırlatma, çok dil, güvenli hesap
- Canlı özet (anonim): bugün aktif kasa sayısı
- CTA: Kayıt Ol / Giriş Yap
- Üst menü: Dil seçici (TR/EN), Giriş, Kayıt

## 2.2 Kullanıcı Paneli (Authenticated)
- Bugünkü kasa listesi
  - Site adı
  - Kasa adı/türü
  - Uygunluk zaman aralığı
  - “Açtım / Açmadım” durumu
  - “Siteye Git” butonu
- Filtreler
  - Sadece bugün aktif
  - Kaçırılmak üzere olanlar
  - Açılmayan kasalar
- Hatırlatıcılar
  - Saat bazlı hatırlatma
  - E-posta / push tercihi
- Aktivite geçmişi

## 2.3 Yönetici Paneli
- Kullanıcı yönetimi
  - Kullanıcı listesi, roller, son giriş
  - Şüpheli aktivite işaretleri
- Kasa yönetimi
  - Yeni kasa kaydı / düzenleme
  - Site bazlı uygunluk kuralları
  - Aktif-pasif yönetimi
- İstatistikler
  - Günlük aktif kasa sayısı
  - Tamamlama oranları
  - En çok kullanılan yönlendirme siteleri
- Sistem sağlığı
  - API hata oranları
  - İş kuyruğu/hatırlatma servis durumu

---

## 3) Tasarım Sistemi (UI/UX)

### Görsel Stil
- Modern, koyu + açık tema destekli
- Kart tabanlı dashboard yapısı
- Güven veren mavi/indigo tonları + başarı için yeşil + uyarı için amber
- Bol whitespace, net tipografi

### Bileşenler
- Topbar (logo, dil switch, profil menü)
- Sidebar (dashboard, kasalar, bildirimler, ayarlar)
- CaseCard
- StatusBadge (Opened / Pending / Expiring)
- ReminderModal
- AdminDataTable

### Responsive Yaklaşım
- Mobile-first
- 320px+ ekranlarda tek kolon
- Tablet: iki kolon kart düzeni
- Desktop: gelişmiş tablo + filtre paneli

### Erişilebilirlik
- WCAG 2.1 AA hedefi
- Klavye navigasyonu
- Renk kontrastı uygunluğu
- Aria label ve semantic HTML

---

## 4) Teknoloji Seçimi (Önerilen Stack)

## Frontend
- **React + Next.js (App Router)**
- UI: Tailwind CSS + component library (shadcn/ui veya MUI)
- i18n: next-intl veya react-i18next
- State: TanStack Query + Zustand

## Backend
- **Node.js (NestJS)** veya **Django**
- REST API (gerekirse GraphQL gateway)
- Auth: JWT + refresh token + rotating refresh strategy

## Veritabanı
- **PostgreSQL** (ana veri)
- Redis (cache, rate limit, queue)
- Prisma veya TypeORM (Node için)

## Altyapı
- Docker + CI/CD (GitHub Actions)
- Reverse proxy: Nginx
- Gözlemleme: Sentry + Prometheus + Grafana
- Cloud depolama: log/backup için S3 uyumlu servis

---

## 5) Veri Modeli (Örnek Şema)

### users
- id (uuid)
- email (unique)
- password_hash
- language_preference (tr/en)
- role (user/admin)
- two_factor_enabled
- created_at, updated_at, last_login_at

### case_sites
- id
- site_name
- site_url
- is_active
- trust_score

### daily_cases
- id
- case_site_id (FK)
- case_name
- description
- start_time
- end_time
- timezone
- active_date

### user_case_status
- id
- user_id (FK)
- daily_case_id (FK)
- status (opened/pending/missed)
- opened_at
- note

### reminders
- id
- user_id
- daily_case_id (nullable)
- channel (email/push)
- remind_at
- sent_at
- status (scheduled/sent/failed)

### audit_logs
- id
- actor_user_id
- action
- resource_type
- resource_id
- ip
- user_agent
- created_at

---

## 6) API Tasarımı (Örnek Endpointler)

## Auth
- `POST /api/v1/auth/register`
- `POST /api/v1/auth/login`
- `POST /api/v1/auth/logout`
- `POST /api/v1/auth/refresh`
- `POST /api/v1/auth/2fa/enable`
- `POST /api/v1/auth/2fa/verify`

## User Cases
- `GET /api/v1/cases/today`
- `GET /api/v1/cases?date=YYYY-MM-DD`
- `POST /api/v1/cases/{caseId}/mark-opened`
- `POST /api/v1/cases/{caseId}/mark-pending`
- `GET /api/v1/user/case-status`

## Reminders
- `POST /api/v1/reminders`
- `GET /api/v1/reminders`
- `PATCH /api/v1/reminders/{id}`
- `DELETE /api/v1/reminders/{id}`

## Admin
- `GET /api/v1/admin/users`
- `PATCH /api/v1/admin/users/{id}/role`
- `GET /api/v1/admin/cases`
- `POST /api/v1/admin/cases`
- `PATCH /api/v1/admin/cases/{id}`
- `GET /api/v1/admin/stats/overview`

---

## 7) Güvenlik ve Gizlilik Standartları

- Şifreler: Argon2id / bcrypt ile hash + salt
- HTTPS zorunlu, HSTS aktif
- JWT kısa ömür + refresh token rotation
- CSRF koruması (cookie tabanlı oturumlarda)
- Rate limiting (özellikle auth endpointleri)
- reCAPTCHA/hCaptcha (register/login abuse koruması)
- Input validation & sanitization
- SQL injection/XSS/SSRF önlemleri
- RBAC (user/admin ayrımı)
- Audit log + admin işlemlerinin kayıt altına alınması
- KVKK/GDPR uyumlu açık rıza ve veri silme süreçleri
- Yedekleme + disaster recovery planı

---

## 8) Çok Dilli Yapı (TR/EN)

- Dil anahtarı üst menüde sabit görünür
- URL bazlı dil: `/tr/...` ve `/en/...`
- Çeviri dosyaları namespace bazlı:
  - `common.json`
  - `auth.json`
  - `dashboard.json`
  - `admin.json`
- Tarih/saat formatı locale bazlı

---

## 9) Hatırlatma ve Yönlendirme Mekanizması

- Kullanıcı kasa bazlı veya genel hatırlatma tanımlar
- Scheduler (cron/queue worker) yaklaşan kasaları kontrol eder
- E-posta veya web push gönderilir
- Bildirim içinde “Siteye Git” deep-link bulunur
- Opsiyonel “AI öneri motoru”:
  - Kullanıcının geçmişine göre en çok kaçırdığı saatleri öğrenir
  - Daha etkili hatırlatma zamanı önerir

---

## 10) Yönetim Paneli KPI Ekranı

- Aktif kullanıcı sayısı (anlık/günlük)
- Ortalama günlük kasa görüntüleme
- Kasa başına açılma oranı
- En popüler yönlendirme siteleri
- Hata oranları, gecikme (p95), başarısız job sayısı

---

## 11) Yol Haritası (MVP -> V2)

## MVP (4-6 hafta)
- Auth (register/login/logout)
- TR/EN dil desteği
- Günlük kasa listesi
- “Açtım/Açmadım” işaretleme
- Basit admin paneli (kasa + kullanıcı listesi)
- E-posta hatırlatıcı

## V1.5
- 2FA
- Gelişmiş istatistikler
- Push notification

## V2
- AI destekli hatırlatma önerileri
- Site güvenilirlik skoru modeli
- Gelişmiş otomasyon asistanı (kural tabanlı)

---

## 12) Kabul Kriterleri (Özet)

- Kullanıcı 60 saniye içinde kayıt olup ilk kasa listesini görebilmeli
- Kullanıcı bir kasayı “açtım” olarak işaretlediğinde dashboard anında güncellenmeli
- Admin yeni bir kasa tanımladığında kullanıcı panelinde doğru zaman aralığında görünmeli
- Dil değişimi tüm arayüzde tutarlı çalışmalı
- Güvenlik testlerinde kritik açık bulunmamalı

---

## 13) Örnek Kullanıcı Akışı

1. Kullanıcı ana sayfaya gelir -> kayıt olur.
2. E-posta doğrulama + ilk giriş.
3. Dashboard’da bugünkü ücretsiz kasaları görür.
4. Bir kasada “Siteye Git” tıklar, geri dönünce “Açtım” işaretler.
5. Akşam için hatırlatıcı kurar.
6. Ertesi gün bildirim alır ve tekrar aksiyon alır.

---

## 14) Sonuç

Bu mimari; güvenli, ölçeklenebilir, çok dilli ve yönetilebilir bir CS2 ücretsiz kasa takip platformu için üretime uygun bir temel sunar. İstersen bir sonraki adımda bunu doğrudan **kod iskeleti (Next.js + NestJS + PostgreSQL)** olarak da başlatabilirim.
