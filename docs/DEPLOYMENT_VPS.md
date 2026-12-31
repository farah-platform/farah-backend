# فرح: النشر على VPS بـ Docker (مع aaPanel)

التشغيل كله من `docker-compose.yml` بجذر المشروع: حاوية **app** (Laravel، نفس `Dockerfile`)
وحاوية **db** (PostgreSQL 16). Nginx تبع aaPanel بيستقبل الدومين وSSL ويحوّل على `127.0.0.1:8010`.
ما في داعي لـ Redis ولا NPM: الكاش والجلسات والطوابير على قاعدة البيانات، ولوحة التحكم Blade.

حاوية app عند كل تشغيل بتعمل لحالها: migrate و db:seed وتوليد Swagger وربط storage
وحساب الأدمن (إذا معرّف بـ .env) والمهام المجدولة كل دقيقة. فما في داعي لـ cron.

## 1. سحب المشروع
```bash
cd /home/farah
git clone https://github.com/farah-platform/farah-backend.git
cd farah-backend
```

## 2. ملف .env
```bash
cp .env.example .env
nano .env
```
عدّل/أضف هدول (والباقي اتركه):
```env
APP_NAME=فرح
APP_ENV=production
APP_DEBUG=false
APP_URL=https://الدومين
APP_KEY=                     # نفس المفتاح القديم إذا موجود، وإلا انظر الخطوة 4

DB_CONNECTION=pgsql
DB_HOST=db
DB_PORT=5432
DB_DATABASE=farah
DB_USERNAME=farah
DB_PASSWORD=كلمة_سر_قوية    # تخترعها إنت؛ PostgreSQL بينعمل فيها أول مرة

APP_PORT=8010                # البورت على السيرفر (غيّره إذا مأخوذ)

MAIL_MAILER=brevo
BREVO_API_KEY=
MAIL_FROM_ADDRESS=
MAIL_FROM_NAME=فرح
GOOGLE_CLIENT_ID=

ADMIN_EMAIL=                 # أول حساب أدمن (اختياري)
ADMIN_PASSWORD=
```
> احذف أي سطر `DB_CONNECTION=sqlite` قديم: لازم كل متغير يكون مرة وحدة.

## 3. التشغيل
```bash
docker compose up -d --build
docker compose logs -f app      # لازم توصل لـ: Server running on [http://0.0.0.0:8000]
```

## 4. إذا ما عندك APP_KEY
```bash
docker compose exec app php artisan key:generate --show
```
انسخ الناتج لـ `APP_KEY=` بملف .env، وبعدين `docker compose up -d`.

## 5. ربط الدومين في aaPanel
1. **Website ← Add site** بالدومين (بدون PHP، Static).
2. **SSL ← Let's Encrypt** وفعّل **Force HTTPS**.
3. **Reverse proxy ← Add**: Target URL = `http://127.0.0.1:8010`.
4. بملف إعداد الـ proxy (Conf) تأكد من هالأسطر داخل `location /`:
   ```nginx
   proxy_set_header Host $host;
   proxy_set_header X-Forwarded-Proto $scheme;
   proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
   ```
   وبإعداد الموقع: `client_max_body_size 20M;` لرفع الصور.

> مهم: بدون `X-Forwarded-Proto` الـ API بيرجع **400** لأنه بيطلب HTTPS.

## 6. الفحص
- `https://الدومين/api/settings` لازم يرجع JSON.
- `https://الدومين/admin/login` صفحة الدخول.

## التحديث
```bash
cd /home/farah/farah-backend
git pull
docker compose up -d --build
```

## أوامر مفيدة
```bash
docker compose ps                                  # حالة الحاويات
docker compose logs --tail 100 app                 # اللوج
docker compose exec app php artisan admin:create --name="مدير النظام" --email=... --role=system.admin
docker compose exec db pg_dump -U farah farah > backup-$(date +%F).sql   # نسخة احتياطية
```
البيانات (قاعدة البيانات والصور) بـ Docker volumes: `farah_db` و `farah_storage`.
**لا تشغّل `docker compose down -v`** لأن `-v` بيمسحهم.
