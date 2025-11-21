# 🎯 SalesHunter - B2B Lead Generation SaaS

Google Places API kullanarak yerel işletmeleri bulup CRM olarak yönetebileceğiniz profesyonel bir SaaS platformu.

## 📚 İçindekiler
- [Proje Hakkında](#-proje-hakkında)
- [Tech Stack](#-tech-stack)
- [Git Workflow](#-git-workflow)
- [Development Roadmap](#-development-roadmap)
- [Environment Setup](#-environment-setup)

---

## 🚀 Proje Hakkında

**Problem:** B2B satış ekipleri yeni müşteri bulmak için saatlerce Google Maps'te manuel arama yapıyor.

**Çözüm:** SalesHunter ile:
- Haritada yarıçap seçerek toplu arama yap (Grid teknolojisi ile 200+ sonuç)
- Telefon numaraları ve web siteleri tek tıkla al
- Koleksiyonlar oluşturup CRM gibi yönet
- Ekip üyeleriyle paylaş (Multi-seat organizasyon yapısı)

---

## 🛠️ Tech Stack

| Kategori | Teknoloji | Neden? |
|----------|-----------|---------|
| **Frontend** | Next.js 15 (App Router) | Server Components, Streaming |
| **Styling** | Tailwind + Shadcn/UI | Hızlı, tutarlı komponentler |
| **Database** | Supabase (PostgreSQL) | RLS, Auth, Realtime |
| **Auth** | Supabase Auth | Email/Password, OAuth ready |
| **Maps** | Google Maps JS API | Google Places verisi için zorunlu (ToS) |
| **API** | Google Places API (New) | Nearby Search + FieldMask ($0.035/req) |
| **Deployment** | Vercel | Edge Functions, Pro (60s timeout) |
| **CDN** | Cloudflare | Static assets, DDoS protection |
| **Payments** | Stripe | Per-seat subscription |

---

## 📦 Git Workflow (Feature Branch Strategy)

### Temel Kurallar
1. **ASLA** `main` branch'e direkt commit atma
2. Her özellik için yeni branch aç
3. Küçük, anlamlı commitler yap
4. Merge etmeden önce test et

### Branch Yapısı
```
main (production-ready kod)
├── feat/landing-page
├── feat/auth-system
├── feat/search-engine
├── feat/map-ui
└── feat/payment-integration
```

### İlk Kurulum (Sadece Bir Kez)
```bash
# Local repo'yu GitHub'a bağla
git init
git add .
git commit -m "chore: initial Next.js setup"
git branch -M main
git remote add origin https://github.com/KULLANICI_ADIN/saleshunter.git
git push -u origin main
```

### Her Yeni Özellik İçin
```bash
# 1. Main'den yeni branch oluştur
git checkout main
git pull origin main
git checkout -b feat/navbar

# 2. Değişiklik yap, test et

# 3. Commit at
git add .
git commit -m "feat: add responsive navbar"

# 4. GitHub'a push et
git push origin feat/navbar

# 5. GitHub'da Pull Request aç, merge et

# 6. Local'i güncelle
git checkout main
git pull origin main
git branch -d feat/navbar
```

### Commit Convention
```
feat: yeni özellik
fix: bug düzeltme
style: stil değişikliği
refactor: kod iyileştirme
docs: dokümantasyon
chore: genel işler (kurulum, config)
```

---

## 🗺️ DEVELOPMENT ROADMAP

Her task'ı tamamladıkça `[ ]` → `[x]` yap ve git commit at.

---

### 🎨 FAZ 0: LANDING PAGE & SETUP - **3-4 Gün**

**Amaç:** Potansiyel müşterilere ürünü tanıtmak, temel kurulumu tamamlamak.

#### TASK 0.1: Proje Kurulumu ⏱️ 1 saat
**Branch:** `feat/project-setup`

- [ ] Shadcn/UI kurulumu
```bash
npx shadcn@latest init
npx shadcn@latest add button input card badge table separator accordion
```
- [ ] Tailwind config'i kontrol et
- [ ] İlk commit ve GitHub'a push

**Kabul Kriteri:** `npm run dev` çalışıyor, shadcn componentleri import edilebiliyor

---

#### TASK 0.2: Navbar Component ⏱️ 2 saat
**Branch:** `feat/navbar`

- [ ] `components/marketing/Navbar.tsx` oluştur
- [ ] Logo, navigation links (Features, Pricing, FAQ)
- [ ] Login/Sign Up butonları
- [ ] Responsive mobile menu
- [ ] Sticky navbar

**Test:** Mobile'da hamburger menu açılıyor mu?

---

#### TASK 0.3: Hero Section ⏱️ 2 saat
**Branch:** `feat/hero`

- [ ] `components/marketing/Hero.tsx` oluştur
- [ ] Headline: "Find Your Next 1000 Customers in Minutes"
- [ ] CTA buttons: "Start Free Trial", "Watch Demo"
- [ ] Gradient background
- [ ] Dashboard preview image (Unsplash)

---

#### TASK 0.4: Features Section ⏱️ 2 saat
**Branch:** `feat/features`

- [ ] 4 ana özellik kartı (Grid Search, Streaming, Credits, Team)
- [ ] İkonlar (lucide-react)
- [ ] Grid layout (responsive)

---

#### TASK 0.5: Pricing Table ⏱️ 3 saat
**Branch:** `feat/pricing`

- [ ] 3 tier: Starter ($49), Agency ($99), Enterprise (Custom)
- [ ] Feature comparison list
- [ ] "Most Popular" badge
- [ ] CTA buttons

---

#### TASK 0.6: FAQ + Footer ⏱️ 2 saat
**Branch:** `feat/faq-footer`

- [ ] Accordion component ile 5-6 soru
- [ ] Footer (Product, Company, Legal links)
- [ ] Copyright

---

#### TASK 0.7: Landing Page Deploy ⏱️ 1 saat

- [ ] Vercel'e bağla (GitHub integration)
- [ ] Environment variables ayarla
- [ ] Production URL test et
- [ ] Arkadaşlarına göster, feedback al

**✅ FAZ 0 Tamamlandı mı?**
- [ ] Landing page live
- [ ] Responsive çalışıyor
- [ ] Tüm linkler doğru

---

### 🏗️ FAZ 1: DATABASE & AUTH - **2-3 Gün**

**Amaç:** Kullanıcı girişi, organizasyon yapısı, veritabanı kurulumu.

#### TASK 1.1: Supabase Projesi ⏱️ 1 saat
**Branch:** `feat/supabase-setup`

- [ ] [supabase.com](https://supabase.com)'da proje oluştur
- [ ] `.env.local` dosyası oluştur:
```bash
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
GOOGLE_PLACES_API_KEY=
NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=
```
- [ ] `.env.local.example` oluştur (secret'lar olmadan)
- [ ] `.gitignore`'a `.env.local` ekle
- [ ] `lib/supabase/client.ts` ve `server.ts` oluştur

**Test:** Supabase client çalışıyor mu? (`supabase.from('users').select()` dene)

---

#### TASK 1.2: Database Schema & RLS ⏱️ 4 saat
**Branch:** `feat/database-schema`

**ÇOK KRİTİK!** Bu adımı dikkatli takip et.

- [ ] Supabase Dashboard → SQL Editor'e git
- [ ] Aşağıdaki tabloları oluştur:
  - [ ] `organizations` (id, name, slug, plan_type, seats, credits, storage_limit)
  - [ ] `users` (id, email, full_name, organization_id, role, auth_id)
  - [ ] `invitations` (email, org_id, token, status)
  - [ ] `collections` (name, org_id, lead_count)
  - [ ] `leads` (google_place_id, name, phone, website, org_id, collection_id, cached_at, expires_at, is_stale)
  - [ ] `search_history` (query, location, radius, credits_spent, org_id)
  - [ ] `activities` (action_type, description, org_id, user_id, lead_id)
  - [ ] `credit_transactions` (type, amount, balance_after, org_id)

- [ ] **RLS Politikaları Ekle** (Her tablo için):
```sql
-- Örnek: organizations tablosu için
ALTER TABLE organizations ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view their org"
ON organizations FOR SELECT
USING (
  id IN (
    SELECT organization_id FROM users WHERE auth_id = auth.uid()
  )
);
```

- [ ] **Trigger Oluştur** (User signup → Otomatik org + user oluşturma):
```sql
CREATE OR REPLACE FUNCTION handle_new_user()
RETURNS TRIGGER AS $$
DECLARE
  new_org_id UUID;
BEGIN
  -- Organizasyon oluştur
  INSERT INTO organizations (name, slug, total_credits)
  VALUES (
    split_part(NEW.email, '@', 1) || '''s Workspace',
    split_part(NEW.email, '@', 1) || '-' || substr(md5(random()::text), 1, 6),
    100
  ) RETURNING id INTO new_org_id;
  
  -- User ekle
  INSERT INTO users (email, full_name, organization_id, role, auth_id)
  VALUES (
    NEW.email,
    COALESCE(NEW.raw_user_meta_data->>'full_name', split_part(NEW.email, '@', 1)),
    new_org_id,
    'admin',
    NEW.id
  );
  
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW EXECUTE FUNCTION handle_new_user();
```

- [ ] SQL'i dosyaya kaydet: `supabase/migrations/001_initial_schema.sql`

**Test:** 
1. Supabase Auth'da test user oluştur
2. `organizations` ve `users` tablolarına otomatik eklendi mi?
3. RLS çalışıyor mu? (Başka user'ın datasını görebiliyor musun? Görmemelisin!)

---

#### TASK 1.3: Auth Pages ⏱️ 4 saat
**Branch:** `feat/auth-pages`

- [ ] `app/auth/login/page.tsx` oluştur
- [ ] `app/auth/register/page.tsx` oluştur
- [ ] Form validation (zod + react-hook-form)
- [ ] Error handling (toast notifications)
- [ ] Success → Redirect `/dashboard`

**Test:**
1. Register ol
2. Supabase'de user + org oluştu mu?
3. Login yap
4. Dashboard'a yönlendirdi mi?

---

#### TASK 1.4: Dashboard Layout ⏱️ 3 saat
**Branch:** `feat/dashboard-layout`

- [ ] `app/dashboard/layout.tsx` oluştur
- [ ] Sidebar navigation (Search, Collections, Settings)
- [ ] Top bar (Org name, Credits, User menu)
- [ ] Logout button
- [ ] Auth middleware (redirect if not logged in)

**Test:** Logged out user dashboard'a girebiliyor mu? (Girmemeli!)

---

### ⚙️ FAZ 2: SEARCH ENGINE (Backend) - **3-4 Gün**

**Amaç:** Google Places API entegrasyonu, grid hesaplama, kredi yönetimi.

#### TASK 2.1: Utility Functions ⏱️ 3 saat
**Branch:** `feat/search-utilities`

- [ ] `lib/search/grid-calculator.ts` oluştur
  - `calculateGrids(centerLat, centerLng, radius)` fonksiyonu
  - Haversine distance calculator
- [ ] `lib/search/cost-calculator.ts` oluştur
  - `calculateSearchCost(radius, maxResults)` fonksiyonu
  - Grid sayısı, API call sayısı, kredi hesaplama
- [ ] TypeScript tipleri ekle
- [ ] Her fonksiyonu console.log ile test et

**Test:**
```typescript
const cost = calculateSearchCost(5000, 100);
console.log(cost); // { estimatedCredits, gridCount, totalApiCalls }
```

---

#### TASK 2.2: Google Places API Integration ⏱️ 4 saat
**Branch:** `feat/google-places`

- [ ] `lib/search/google-places.ts` oluştur
- [ ] `searchGridWithGoogle()` fonksiyonu
- [ ] **FieldMask kullan:** `internationalPhoneNumber`, `websiteUri` (Tek request'te al!)
- [ ] Pagination (next_page_token) handle et
- [ ] Rate limiting (200ms delay between requests)
- [ ] Error handling

**Test:** Postman'de manuel API çağrısı yap:
```bash
curl -X POST \
  https://places.googleapis.com/v1/places:searchNearby \
  -H "X-Goog-Api-Key: YOUR_KEY" \
  -H "X-Goog-FieldMask: places.id,places.displayName,places.internationalPhoneNumber"
```

---

#### TASK 2.3: Search API Route (Streaming) ⏱️ 6 saat
**Branch:** `feat/search-api`

- [ ] `app/api/search/route.ts` oluştur
- [ ] **ÖNEMLI:** `export const maxDuration = 60;` ekle
- [ ] Auth check (Supabase server client)
- [ ] Kredi kontrolü (yetersiz bakiye → 402 error)
- [ ] Kredi rezervasyonu (işlem başında)
- [ ] Grid calculation
- [ ] **Streaming Response:**
```typescript
const stream = new ReadableStream({
  async start(controller) {
    for (const grid of grids) {
      const results = await searchGridWithGoogle(grid);
      controller.enqueue(encoder.encode(`data: ${JSON.stringify(results)}\n\n`));
    }
    controller.close();
  }
});
return new Response(stream, { headers: { 'Content-Type': 'text/event-stream' } });
```
- [ ] Kredi iadesi (tahmin > gerçek harcama ise)
- [ ] `search_history` kaydı

**Test (Postman):**
```json
POST http://localhost:3000/api/search
Authorization: Bearer SUPABASE_JWT_TOKEN
{
  "query": "cafe",
  "latitude": 41.0082,
  "longitude": 28.9784,
  "radiusMeters": 5000,
  "maxResults": 60
}
```

**Kontrol:**
- [ ] Kredi düştü mü? (`organizations.used_credits`)
- [ ] Stream çalışıyor mu?
- [ ] `search_history` tablosuna kayıt düştü mü?

---

### 🗺️ FAZ 3: MAP UI (Frontend) - **4-5 Gün**

**Amaç:** Harita üzerinde arama yapma, sonuçları görüntüleme.

#### TASK 3.1: Google Maps Setup ⏱️ 2 saat
**Branch:** `feat/google-maps`

- [ ] `npm install @vis.gl/react-google-maps`
- [ ] `app/dashboard/search/page.tsx` oluştur
- [ ] Basit harita render et
- [ ] API key `.env.local`'de mi kontrol et

**Test:** Harita görünüyor mu? Zoom/pan çalışıyor mu?

---

#### TASK 3.2: Search Controls UI ⏱️ 4 saat
**Branch:** `feat/search-controls`

- [ ] Sol panel: Search form
  - [ ] Query input (cafe, restaurant, etc.)
  - [ ] Radius slider (500m - 10km)
  - [ ] Max results input
  - [ ] **Cost estimate display** (slider hareket ettikçe güncelle)
  - [ ] Credit balance display
- [ ] Haritada Circle component (arama alanı gösterimi)
- [ ] Haritaya tıklayınca merkez güncelleme

**Test:** Slider hareket ettirince:
- Circle büyüyor/küçülüyor mu?
- Cost estimate real-time güncelliyor mu?

---

#### TASK 3.3: Streaming Search Integration ⏱️ 6 saat
**Branch:** `feat/streaming-search`

- [ ] Search butonu onClick handler
- [ ] API'ye fetch (streaming mode)
- [ ] ReadableStream reader kur
- [ ] Server-Sent Events parse et
- [ ] Gelen sonuçları state'e ekle
- [ ] Haritada Marker'ları render et (progressive)
- [ ] Progress bar/indicator
- [ ] Error handling (toast)

```typescript
const handleSearch = async () => {
  const response = await fetch('/api/search', {
    method: 'POST',
    body: JSON.stringify({ query, latitude, longitude, radiusMeters })
  });
  
  const reader = response.body?.getReader();
  const decoder = new TextDecoder();
  
  while (true) {
    const { done, value } = await reader!.read();
    if (done) break;
    
    const chunk = decoder.decode(value);
    const data = JSON.parse(chunk.slice(6)); // "data: " kısmını at
    
    if (data.type === 'progress') {
      setResults(prev => [...prev, ...data.gridResults]);
    }
  }
};
```

**Test:**
- [ ] Arama yapınca pinler real-time beliriyor mu?
- [ ] Progress göstergesi çalışıyor mu?
- [ ] Kredi düşüyor mu?

---

#### TASK 3.4: Results Sidebar ⏱️ 3 saat
**Branch:** `feat/results-sidebar`

- [ ] Sağ panel: Sonuç listesi
- [ ] Card component (name, address, rating)
- [ ] "Add to Collection" button
- [ ] Haritadaki pin ile senkronizasyon (hover → highlight)

---

### 💾 FAZ 4: CRM SYSTEM - **3-4 Gün**

**Amaç:** Lead kaydetme, koleksiyon yönetimi, 30-gün cache.

#### TASK 4.1: Collections CRUD ⏱️ 4 saat
**Branch:** `feat/collections`

- [ ] `app/api/collections/route.ts` (GET, POST)
- [ ] `app/api/collections/[id]/route.ts` (GET, PATCH, DELETE)
- [ ] `app/dashboard/collections/page.tsx`
- [ ] Create collection modal
- [ ] List view (grid/list toggle)

---

#### TASK 4.2: Save Leads API ⏱️ 4 saat
**Branch:** `feat/save-leads`

- [ ] `app/api/leads/route.ts`
- [ ] Storage limit kontrolü
- [ ] `google_data_expires_at = NOW() + 30 days`
- [ ] Duplicate handling (ON CONFLICT google_place_id)
- [ ] `organizations.used_storage` güncelle

**Test:** Aynı lead'i 2 kere kaydetmeyi dene (hata vermeli)

---

#### TASK 4.3: Leads Table & Lazy Loading ⏱️ 6 saat
**Branch:** `feat/leads-table`

- [ ] `app/dashboard/collections/[id]/page.tsx`
- [ ] Shadcn Table component
- [ ] Pagination (10 per page)
- [ ] **Stale data warning:** `is_stale = true` ise badge göster
- [ ] Refresh button (lazy load stale leads)
- [ ] Edit lead (status, notes, priority)
- [ ] Delete lead

**Test:** 
1. Lead kaydet
2. Supabase'de `google_data_expires_at`'ı geçmiş tarihe çek
3. `mark_stale_leads()` function'ı çalıştır
4. Page'e git, "Outdated" badge görünüyor mu?

---

#### TASK 4.4: Cron Job (30-Day Cleanup) ⏱️ 2 saat
**Branch:** `feat/cron-cleanup`

- [ ] `app/api/cron/cleanup/route.ts` oluştur
- [ ] `mark_stale_leads()` function çağır
- [ ] Auth header kontrolü (CRON_SECRET)
- [ ] `vercel.json` oluştur:
```json
{
  "crons": [{
    "path": "/api/cron/cleanup",
    "schedule": "0 3 * * *"
  }]
}
```

**Test:** Manuel çağır: `curl http://localhost:3000/api/cron/cleanup -H "Authorization: Bearer SECRET"`

---

### 👥 FAZ 5: TEAM COLLABORATION - **2-3 Gün**

**Amaç:** Davetiye sistemi, RBAC, multi-seat management.

#### TASK 5.1: Invite System ⏱️ 4 saat
**Branch:** `feat/invite-system`

- [ ] `app/api/invitations/route.ts`
- [ ] Seat limiti kontrolü
- [ ] Token oluştur (UUID)
- [ ] Email gönderimi (Resend/SendGrid)

---

#### TASK 5.2: Accept Invitation Flow ⏱️ 3 saat
**Branch:** `feat/accept-invitation`

- [ ] `app/auth/invite/[token]/page.tsx`
- [ ] Token validation
- [ ] Register form (invitation ile pre-filled)
- [ ] User oluştur → Org'a ekle
- [ ] `organizations.seats_used++`

---

#### TASK 5.3: Team Settings Page ⏱️ 3 saat
**Branch:** `feat/team-settings`

- [ ] `app/dashboard/settings/team/page.tsx`
- [ ] Member listesi
- [ ] Role değiştirme (sadece admin)
- [ ] Remove member
- [ ] Invite button

---

### 💳 FAZ 6: PAYMENTS - **4-5 Gün**

**Amaç:** Stripe entegrasyonu, per-seat pricing, fatura yönetimi.

#### TASK 6.1: Stripe Setup ⏱️ 2 saat
**Branch:** `feat/stripe-setup`

- [ ] Stripe hesabı aç
- [ ] Products oluştur: Starter, Agency, Enterprise
- [ ] Webhook endpoint setup
- [ ] `.env.local`'e keys ekle

---

#### TASK 6.2: Checkout Flow ⏱️ 6 saat
**Branch:** `feat/checkout`

- [ ] `app/api/stripe/checkout/route.ts`
- [ ] Stripe Checkout Session oluştur
- [ ] Success/cancel URLs
- [ ] Quantity = seats

---

#### TASK 6.3: Webhook Handler ⏱️ 6 saat
**Branch:** `feat/stripe-webhook`

- [ ] `app/api/stripe/webhook/route.ts`
- [ ] `checkout.session.completed` → Org update
- [ ] `customer.subscription.updated` → Seats güncelle
- [ ] `invoice.payment_failed` → Notify admin

---

#### TASK 6.4: Billing Dashboard ⏱️ 4 saat
**Branch:** `feat/billing-dashboard`

- [ ] `app/dashboard/settings/billing/page.tsx`
- [ ] Current plan display
- [ ] Usage metrics (credits, storage)
- [ ] Upgrade/downgrade buttons
- [ ] Invoice history

---

## 🎯 PROGRESS TRACKER

### Tamamlanan Fazlar
- [ ] FAZ 0: Landing Page & Setup
- [ ] FAZ 1: Database & Auth
- [ ] FAZ 2: Search Engine
- [ ] FAZ 3: Map UI
- [ ] FAZ 4: CRM System
- [ ] FAZ 5: Team Collaboration
- [ ] FAZ 6: Payments

### Şu An Üzerinde Çalıştığım
**Bugün:** TASK 0.1 - Proje kurulumu

**Hedefim:** Bu hafta FAZ 0 ve FAZ 1'i tamamlamak

---

## 📝 Environment Setup

### Gerekli API Keys
```bash
# Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

# Google
GOOGLE_PLACES_API_KEY=
NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=

# Stripe (FAZ 6'da)
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=

# Email (FAZ 5'te)
RESEND_API_KEY=

# Cron Secret
CRON_SECRET=
```

### Development Commands
```bash
npm run dev        # Dev server
npm run build      # Production build
npm run lint       # ESLint
npm run type-check # TypeScript check
```

---

## ⚠️ KRİTİK NOTLAR

### Google API Kuralları
- **Nearby Search:** 20 sonuç/request, $0.035/request (FieldMask ile)
- **Maps JS API:** 28,500 yükleme/ay bedava
- **ToS:** Google verisi = Google haritası (Leaflet/Mapbox yasak!)
- **Cache:** 30 günde bir yenilenmeli

### Vercel Limitler
- **Timeout:** Pro plan 60s (max 30 grid/search)
- **Function Executions:** 1M/month (Pro)
- **Bandwidth:** 1TB/month (Pro)

### Güvenlik
- RLS politikalarını mutlaka kur
- Service role key'i sadece server-side kullan
- API rate limiting ekle (production'da)

### Git Best Practices
- Her feature = Yeni branch
- Küçük, atomik commitler
- Main'e direkt push YOK
- PR merge sonrası local branch sil

---

## 🚀 Getting Started

```bash
# 1. Repo'yu klonla
git clone https://github.com/KULLANICI_ADIN/saleshunter.git
cd saleshunter

# 2. Dependencies
npm install

# 3. Environment variables
cp .env.local.example .env.local
# .env.local'i doldur

# 4. Dev server
npm run dev
```

Tarayıcıda `http://localhost:3000` aç.

---

## 📞 Yardım

Takıldığında:
1. README'deki task detaylarını tekrar oku
2. Danışmanınla konuş
3. GitHub Issues aç

---

**Son Güncelleme:** 2024-11-21  
**Proje Durumu:** FAZ 0 Başlangıç
