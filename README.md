# Human QR · Café ordering and service

A guest scans a table's QR code, places an order and follows its progress. The cashier confirms the order, the waiter delivers it and the cashier records payment. The application keeps those responsibilities separate so a delivery can be completed while its bill is still open.

[Local setup](#local-setup) · [Walkthrough](#walkthrough) · [Türkçe](#turkce) · [Kurulum rehberi](KURULUM.md)

## How the application works

| Component | Responsibility |
| --- | --- |
| Laravel and SQLite | Store menu items, table orders and payments during local development |
| Queue worker | Process background jobs |
| Laravel Reverb | Broadcast live updates to connected screens |
| Vite | Serve frontend assets during development |

The [web routes](routes/web.php) connect the menu, table and staff screens. The [seeder](database/seeders/HumanSeeder.php) supplies sample menu data. A normal seed creates no staff accounts.

## Local setup

Use PHP 8.3 or a compatible newer PHP 8 release, Composer, Node.js, npm and the PHP SQLite extension. Start in a fresh checkout with a dedicated local database. The following commands use Bash.

```bash
composer install
npm ci
cp -n .env.example .env
php artisan key:generate
touch database/database.sqlite
```

Before running migrations, check the local `.env` file.

- Set `APP_ENV=local` and `DB_CONNECTION=sqlite`. Leave `DB_DATABASE` empty to use `database/database.sqlite`.
- Generate a local Reverb secret with `php -r 'echo bin2hex(random_bytes(32)), PHP_EOL;'` and set `REVERB_APP_SECRET` to its output.
- For the staff walkthrough, set `LOCAL_DEMO_PASSWORD` to a unique local password of at least 12 characters before seeding. Leave it unset to skip account creation. Keep both values out of Git.

```bash
php artisan migrate --seed
php artisan storage:link
composer run dev
```

The [Composer script](composer.json) starts the app on port 8080, a queue listener, Reverb and Vite. The local template assigns port 8081 to Reverb.

## Walkthrough

1. Open the [menu](http://127.0.0.1:8080/menu) to browse sample items. Use a table-specific QR link to place a test order.
2. Open the [staff login](http://127.0.0.1:8080/admin/giris) in a separate browser profile. With demo seeding enabled, use `cashier@example.invalid` to confirm the order and mark it ready.
3. Use `waiter@example.invalid` to complete the delivery. Check that the cashier can still see the unpaid order.
4. Record a partial payment and then the remaining balance. The order should close only after the full amount is covered.

The optional administrator account is `admin@example.invalid`. Seeding again leaves existing account passwords unchanged. The local POS driver is disabled. Cash and manual card entries are test records and do not charge a card.

## Checks

Run `php artisan test` against a separate test database and `npm run build` to compile frontend assets. If the menu loads but live updates stop, check the queue worker, the Reverb process and the WebSocket port in `.env`.

<a id="turkce"></a>

## Türkçe

## Proje açıklaması

Bu projede QR menüden başlayıp kafe içi sipariş, kasa ve garson görev akışını local ortamda geliştirebileceğim bir Laravel uygulaması hazırladım. Amacım tek bir geliştirme ortamında QR siparişten ödeme kaydına kadar ana operasyonu takip edebilmekti.

Proje paylaşım için local geliştirme odaklı tutuldu. Bu README içinde uzak ortam kurulum adımı yoktur.

Bu repo local geliştirme ortamı için hazırlanmıştır. Gerçek POS entegrasyonu aktif değildir. POS sürücüsü varsayılan olarak disabled durumdadır.

## Mevcut özellikler

- QR menü üzerinden masa bazlı sipariş alma
- Kasa ekranında siparişleri onaylama ve takip etme
- Ürün kalemleri için hazırlık durumlarını yönetme
- Garson PWA ekranında teslim görevlerini görme
- Nakit ve manuel kart ödeme kaydı oluşturma
- Ödeme kayıtlarını `payments` tablosunda tutma
- Tam ödeme sonrası sipariş kapanışını yönetme
- SQLite ile local geliştirme
- Reverb ve queue ile anlık bildirim altyapısı

## Sistem akışı

Kısa akış şu şekilde:

1. Kullanıcı QR menüden sipariş verir.
2. Kasa siparişi onaylar.
3. Kasa hazırlık durumunu yönetir.
4. Hazır ürün garson ekranına görev olarak düşer.
5. Garson ürünü teslim eder.
6. Ödeme sadece kasadan alınır.
7. Tam ödeme sonrası sipariş kapanır.

Operasyonun hedef akışı:

```text
QR siparişi
→ Kasa onayı
→ Hazırlanıyor
→ Hazır
→ Garson PWA'ya teslim görevi
→ Garson teslim etti
→ Hesap talebi
→ Ödeme yalnızca kasadan
→ Sipariş kapandı
```

## Kullanılan teknolojiler

- Laravel
- PHP
- Blade
- JavaScript
- Vite
- SQLite
- Laravel Reverb
- Laravel Queue
- PHPUnit / Laravel test altyapısı

## Roller

- **Admin:** yönetim ve kasa işlemlerini yapabilir.
- **Cashier:** kasa merkezli sipariş ve ödeme işlemlerini yönetebilir.
- **Waiter:** garson ekranından görev alabilir ve teslim sürecini tamamlayabilir.

Garson rolü ödeme alamaz, siparişi kapatamaz, fiyat değiştiremez ve POS işlemi başlatamaz.

## Ödeme yapısı

Bu projede nakit ve manuel kart ödeme akışları local test için kullanılabilir. Ödeme kayıtları `payments` tablosunda tutulur. Eski `orders.payment_method` alanı geriye uyumluluk için korunur.

Sipariş yalnızca başarılı ödeme toplamı sipariş toplamına ulaştığında kapanır. Kısmi ödeme varsa sipariş açık kalır.

## POS entegrasyonu notu

Bu projede gerçek POS entegrasyonu aktif değildir. POS sürücüsü local geliştirme ortamında varsayılan olarak disabled durumdadır. Nakit ve manuel kart ödeme akışları local test için kullanılabilir. Gerçek cihaz/SDK olmadan POS bağlantısı aktif edilmemelidir.

## Local kurulum

Komutları Windows PowerShell üzerinden çalıştırıyorum:

```powershell
composer install
npm install
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
# .env içinde REVERB_APP_SECRET için benzersiz bir yerel değer tanımlayın.
php artisan key:generate
if (-not (Test-Path database/database.sqlite)) { New-Item database/database.sqlite -ItemType File }
php artisan migrate --seed
php artisan storage:link
composer run dev
```

Uygulama localde şu adreste açılır:

```text
http://127.0.0.1:8080
```

Vite geliştirme servisi:

```text
http://127.0.0.1:5173
```

## SQLite kurulumu

Local geliştirme için SQLite kullanıyorum. `.env.example` dosyasında varsayılan bağlantı şu şekildedir:

```env
DB_CONNECTION=sqlite
DB_DATABASE=
```

SQLite dosyasını oluşturmak için:

```powershell
if (-not (Test-Path database/database.sqlite)) { New-Item database/database.sqlite -ItemType File }
php artisan migrate --seed
```

`database/database.sqlite` local dosyadır ve repoya eklenmez.

## Tek komutla çalıştırma

Local geliştirme için ana komut:

```powershell
composer run dev
```

Bu komut aynı anda Laravel servisini, queue sürecini, Reverb sürecini ve Vite geliştirme servisini başlatır.

## Manuel çalıştırma

Tek komut çalışmazsa ayrı PowerShell terminallerinde şu komutlar kullanılabilir:

```powershell
php artisan serve --host=127.0.0.1 --port=8080
```

```powershell
npm run dev -- --host 127.0.0.1
```

```powershell
php artisan queue:work
```

```powershell
php artisan reverb:start
```

## Test ve build komutları

Test:

```powershell
php artisan test
```

Build:

```powershell
npm run build
```

## Sık karşılaşılan local hatalar

### database.sqlite bulunamadı

SQLite dosyası yoksa oluştur:

```powershell
if (-not (Test-Path database/database.sqlite)) { New-Item database/database.sqlite -ItemType File }
php artisan migrate --seed
```

### APP_KEY eksik

`.env` içinde `APP_KEY` boşsa:

```powershell
php artisan key:generate
```

### Vite CORS hatası

Uygulamayı `http://127.0.0.1:8080` üzerinden aç. Vite `http://127.0.0.1:5173` üzerinde çalışır. Sorun devam ederse `composer run dev` komutunu kapatıp yeniden başlat.

### Storage görselleri görünmüyor

Storage link eksik olabilir:

```powershell
php artisan storage:link
```

### composer run dev çalışmıyor

Önce bağımlılıkları tekrar kur:

```powershell
composer install
npm install
```

## Geliştirme notları

Bu proje local geliştirme için hazırlanmış bir kafe otomasyonu çalışmasıdır. Öncelik QR menü, kasa ve garson operasyonunun stabil ilerlemesidir. Daha sonra gerçek POS entegrasyonu, audit log, iade/iptal ve raporlama gibi alanlar geliştirilebilir.

## Yerel deneme hesapları

Varsayılan kurulum kullanıcı oluşturmaz. Yalnızca boş bir yerel geliştirme veritabanında deneme hesapları için `APP_ENV=local` ayarını kullanın. Git'e eklenmeyen `.env` dosyasında `LOCAL_DEMO_PASSWORD` değerine en az 12 karakterlik benzersiz bir deneme parolası verin ve `php artisan db:seed` çalıştırın. Hesaplar `admin@example.invalid`, `waiter@example.invalid` ve `cashier@example.invalid` adresleriyle oluşturulur. Mevcut hesapların parolaları değişmez. Üretimde bu ayarı tanımlamayın.
