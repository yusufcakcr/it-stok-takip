<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
  <img alt="IT Stok Takip: donanım, lisans ve sarf malzemesi tek panelde" src=".github/assets/banner-light.svg" width="100%">
</picture>

<p>IT ekipleri için Türkçe arayüzlü envanter paneli: donanımı, yazılım lisanslarını, sarf malzemesini ve her stok giriş çıkışını tek yerden izleyin.</p>

[![CI durumu][ci-badge]][ci-workflow]
![Next.js 16.3](https://img.shields.io/badge/Next.js-16.3-000000?style=flat-square&logo=next.js&logoColor=white)
![Prisma 6.7](https://img.shields.io/badge/Prisma-6.7-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Auth.js v5](https://img.shields.io/badge/Auth.js-v5-2563EB?style=flat-square)
[![MIT lisansı](https://img.shields.io/badge/lisans-MIT-0891B2?style=flat-square)](LICENSE)
[![Canlı sürüm](https://img.shields.io/badge/canl%C4%B1-vercel-0EA5E9?style=flat-square&logo=vercel&logoColor=white)][live]

<a href="#ekranlar"><b>Ekranlar</b></a> ·
<a href="#özellikler"><b>Özellikler</b></a> ·
<a href="#mimari"><b>Mimari</b></a> ·
<a href="#hızlı-başlangıç"><b>Hızlı başlangıç</b></a> ·
<a href="#güvenlik"><b>Güvenlik</b></a> ·
<a href="#lisans"><b>Lisans</b></a>

</div>

[ci-badge]: https://img.shields.io/github/actions/workflow/status/yusufcakcr/it-stok-takip/ci.yml?branch=main&style=flat-square&label=CI&logo=githubactions&logoColor=white
[ci-workflow]: https://github.com/yusufcakcr/it-stok-takip/actions/workflows/ci.yml
[live]: https://it-stok-takip-eta.vercel.app

## Ekranlar

<p align="center">
  <img src=".github/assets/screenshot-dashboard.png" alt="Gösterge paneli: kategori sayaçları, düşük stok uyarıları, süresi dolan lisanslar ve son stok hareketleri" width="100%">
  <br><sub><b>Gösterge paneli</b> <code>/dashboard</code></sub>
</p>

<table>
  <tr>
    <td width="50%"><img src=".github/assets/screenshot-hardware.png" alt="Donanım listesi: marka, model, seri numarası, konum ve stok; eşik altındaki ürünler uyarı işaretli"></td>
    <td width="50%"><img src=".github/assets/screenshot-licenses.png" alt="Lisans listesi: maskeli lisans anahtarı, bitiş tarihi rozetleri ve stok"></td>
  </tr>
  <tr>
    <td align="center"><b>Donanım</b> <code>/hardware</code></td>
    <td align="center"><b>Lisanslar</b> <code>/licenses</code></td>
  </tr>
  <tr>
    <td width="50%"><img src=".github/assets/screenshot-logs.png" alt="İşlem günlüğü: tarih, kullanıcı, işlem, detay ve kategori sütunları, tarih ve kategori filtresi"></td>
    <td width="50%"><img src=".github/assets/screenshot-reports.png" alt="Raporlar: donanım ve lisans stok durumu tabloları, CSV indirme ve yazdırma düğmeleri"></td>
  </tr>
  <tr>
    <td align="center"><b>İşlem günlüğü</b> <code>/logs</code></td>
    <td align="center"><b>Raporlar</b> <code>/reports</code></td>
  </tr>
</table>

<details>
<summary><b>Giriş ve kayıt ekranları</b></summary>
<br>
<table>
  <tr>
    <td width="50%"><img src=".github/assets/screenshot-login.png" alt="Giriş ekranı: kullanıcı adı veya e-posta ve şifre alanları"></td>
    <td width="50%"><img src=".github/assets/screenshot-signup.png" alt="Kayıt ekranı: kullanıcı adı, e-posta, ad soyad ve şifre alanları"></td>
  </tr>
  <tr>
    <td align="center"><b>Giriş</b> <code>/login</code></td>
    <td align="center"><b>Kayıt</b> <code>/signup</code></td>
  </tr>
</table>

</details>

> [!NOTE]
> Panel görüntüleri yerel geliştirme ortamında, kurgusal test verisiyle alındı; gerçek bir şirketin envanteri değil. Giriş ve kayıt ekranları [canlı sürümden][live].

Uygulama şirket içi IT envanterindeki dağınıklığı toplamak için yazıldı. Demirbaşlar ve sarf malzemeleri anlık görünür, süresi yaklaşan lisanslar önceden fark edilir, her stok hareketi kimin ne zaman yaptığıyla birlikte kayda geçer.

## Özellikler

| Alan | Neler var |
|---|---|
| **Donanım** | Laptop, monitör, dock, IP telefon gibi demirbaşlar için marka, model, seri numarası ve konum (ör. Sunucu Odası, IT Deposu) kaydı. Her ürüne ayrı düşük stok eşiği. |
| **Lisanslar** | Microsoft 365, Adobe Creative Cloud, AutoCAD, antivirüs gibi yazılımlar için ad, adet ve bitiş tarihi. Lisans anahtarı listede maskeli görünür (`****` ve son 4 karakter). 30 gün içinde dolan veya süresi geçmiş lisanslar panoda uyarı olarak çıkar. |
| **Sarf malzemesi** | Patch kablo, HDMI kablo, pil, termal macun, USB bellek gibi kalemler; serbest birim alanı (Adet, Kutu, Paket, Metre). Eşik altına inen kalem düşük stok sayılır. |
| **Stok hareketleri** | Ürün bazında tek tıkla giriş veya çıkış. Miktar, açıklama, kullanıcı ve zaman damgası tutulur; eksi stoğa düşmek mümkün değildir. |
| **Gösterge paneli** | Kategori bazlı ürün ve adet sayaçları, düşük stok listesi, dolmak üzere olan lisanslar ve son 10 stok hareketi. |
| **Raporlar** | Genel stok durumu, tarih aralıklı stok hareketleri ve düşük stok raporu. Excel'de Türkçe karakterler bozulmasın diye UTF-8 BOM'lu `.csv` indirme ve yazdırma görünümü. |
| **Roller ve günlük** | `ADMIN` envanteri ve kullanıcıları yönetir. `USER` günlük stok işlerini yapar; bu işlemler işlem günlüğüne yazılır ve günlüğü yalnız yönetici görür. Yönetici işlemleri günlüğe yazılmaz. |
| **Arayüz** | Koyu lacivert kurumsal tema, mobilde çekmece menü, Türkçe hata ve bildirim mesajları (`sonner`), özel 404 sayfası. |

<details>
<summary><b>Kullanıcı yönetimi kuralları</b></summary>

- Kayıt uç noktası (`POST /api/signup`) yalnız sistemde hiç kullanıcı yokken herkese açıktır ve ilk hesap `ADMIN` olur. Sonrasında `/signup` formu görünmeye devam eder ama yeni hesabı yalnız yönetici açabilir; başkasının isteği 403 ile döner.
- Sistem en fazla 5 kullanıcıya izin verir; sınırı `MAX_USERS` ile değiştirebilirsiniz.
- Yönetici kendi hesabını silemez. Son yönetici silinemez, rolü de düşürülemez.

</details>

## Mimari

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/architecture-dark.svg">
  <img alt="İstek akışı: tarayıcı, proxy.ts, API rotaları, Prisma ve PostgreSQL; altında Auth.js oturumu ve tek transaction içindeki stok hareketi adımları" src=".github/assets/architecture-light.svg" width="100%">
</picture>

| Katman | Kullanılan |
|---|---|
| Uygulama | Next.js 16.3 (App Router), React 19.2, TypeScript 5.6 |
| Arayüz | Tailwind CSS 3.4, Radix UI tabanlı shadcn/ui bileşenleri, Lucide ikonları |
| Veri | Prisma 6.7, PostgreSQL (Neon, Supabase, Docker ya da yerel kurulum) |
| Kimlik | Auth.js v5 (next-auth 5.0.0-beta.32), kimlik bilgisiyle giriş, bcryptjs |
| Yetki | `proxy.ts` rota katmanı ve her rotada `requireUser()` kontrolü |
| Doğrulama | Zod şemaları (`lib/validation.ts`) |
| Test ve CI | Vitest, GitHub Actions (tip denetimi, lint, test) |

<details>
<summary><b>Proje yapısı</b></summary>

```text
app/
├── (authenticated)/   dashboard, hardware, licenses, consumables, reports, logs, admin/users
├── api/               hardware, licenses, consumables, stock-movement, dashboard, reports, logs, users, signup, auth
├── login/  signup/    giriş gerektirmeyen sayfalar
└── not-found.tsx      özel 404
components/            uygulama bileşenleri, layouts/, ui/ (shadcn/ui)
hooks/                 use-item-crud, use-pagination, use-toast
lib/                   item-routes (ortak CRUD), stock, validation, session-token, activity, api-auth
prisma/schema.prisma   User, Hardware, License, Consumable, StockMovement, ActivityLog ve Auth.js tabloları
scripts/               seed.ts, safe-seed.ts, reset-admin.ts
tests/                 validation, item-routes, session-token, stock
auth.ts  proxy.ts      Auth.js yapılandırması ve rota koruması
```

</details>

## Hızlı başlangıç

Node.js 20.9 veya üstü ve bir PostgreSQL veritabanı gerekir.

**1. Depoyu klonlayın ve bağımlılıkları kurun**

```bash
git clone https://github.com/yusufcakcr/it-stok-takip.git
cd it-stok-takip
npm install
```

`npm install` sonunda `prisma generate` kendiliğinden çalışır.

**2. Ortam değişkenlerini ayarlayın**

```bash
cp .env.example .env
```

| Değişken | Zorunlu | Açıklama |
|---|---|---|
| `DATABASE_URL` | Evet | PostgreSQL bağlantı adresi |
| `AUTH_SECRET` | Evet | Oturum imzalama anahtarı. `openssl rand -base64 32` ile üretebilirsiniz. |
| `NEXTAUTH_URL` | Canlıda | Uygulamanın adresi |
| `MAX_USERS` | Hayır | Azami kullanıcı sayısı, varsayılan 5 |
| `SEED_ADMIN_EMAIL`<br>`SEED_ADMIN_PASSWORD` | Hayır | Seed ile ilk yöneticiyi oluşturmak için. `SEED_ADMIN_USERNAME` ve `SEED_ADMIN_NAME` de verilebilir. |

> [!IMPORTANT]
> `.env` dosyası `.gitignore` kapsamındadır, commit etmeyin.

**3. Veritabanını hazırlayın**

```bash
npx prisma db push
npm run seed
```

Seed örnek envanter kayıtlarını ekler ve kaynak kodda şifre taşımaz. İlk yöneticiyi seed ile oluşturmak isterseniz `.env` içine `SEED_ADMIN_EMAIL` ve en az 8 karakterlik `SEED_ADMIN_PASSWORD` ekleyin. Eklemezseniz yönetici oluşturulmaz; ilk hesabı `/signup` ekranından açarsınız.

**4. Çalıştırın**

```bash
npm run dev                    # geliştirme
npm run build && npm run start # production
```

Tarayıcıda `http://localhost:3000` adresini açın. VPS, Docker veya Vercel üzerine kurulum adımları [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md) dosyasında.

## Güvenlik

- Uygulamada varsayılan şifre yok. İlk hesap `/signup` ekranından ya da seed değişkenleriyle oluşur.
- Parolalar bcrypt (cost 12) ile saklanır, asgari uzunluk 8 karakterdir.
- `/admin/*`, `/logs`, `/api/users` ve `/api/logs` yalnız `ADMIN` rolüne açıktır. Kontrol hem `proxy.ts` katmanında hem de rotanın içinde (`requireUser`) yapılır.
- Oturum her istekte veritabanıyla eşitlenir: silinen hesabın oturumu düşer, rol değişikliği hemen geçerli olur, parola değişince o hesabın açık oturumları kapanır (`lib/session-token.ts`).
- Stok giriş çıkışı atomik `increment` ve koşullu `decrement` ile tek transaction içinde yazılır. Aynı anda gelen iki hareket birbirini ezmez, stok eksiye düşmez.

## Doğrulama

```bash
npm run lint       # ESLint
npm run typecheck  # TypeScript tip denetimi
npm test           # Vitest birim testleri (33 test)
npm run build      # production build
```

İlk üçü her push ve pull request'te [GitHub Actions][ci-workflow] ile çalışır (`.github/workflows/ci.yml`). Testler doğrulama şemalarını, ortak CRUD rotalarını, oturum eşitlemeyi ve stok hesaplarını kapsar. Sürüm notları [CHANGELOG.md](CHANGELOG.md) dosyasında.

## Lisans

[MIT](LICENSE) lisansıyla dağıtılır.
