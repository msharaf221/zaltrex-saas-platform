# Zaltrex — منصة الموقع والـSaaS

موقع الشركة + لوحة إدارة + نظام طلبات، عربي/إنجليزي.
Next.js (App Router) + Prisma + NextAuth + Resend.

## التشغيل على جهاز جديد

```bash
npm install                 # بيعمل prisma generate تلقائيًا (postinstall)
cp .env.example .env        # واملا القيم (الجدول تحت)
npx prisma db push          # يبني قاعدة البيانات
npm run dev                 # http://localhost:3000
```

- لوحة الإدارة على `/admin`، والدخول بحساب الأدمن من متغيرات البيئة.

## متغيرات البيئة

| المتغير | إيه هو |
|---|---|
| `DATABASE_URL` | اتصال قاعدة البيانات (Prisma) |
| `NEXTAUTH_SECRET` | مفتاح تشفير الجلسات |
| `NEXTAUTH_URL` | رابط الموقع (لازم يطابق رابط النشر) |
| `ADMIN_EMAIL` / `ADMIN_PASSWORD` | أول حساب أدمن |
| `RESEND_API_KEY` / `ADMIN_NOTIFICATION_EMAIL` | إرسال إشعارات الطلبات |

## تحذير مهم قبل النشر

سكربت `npm run build` بيشغّل:

```
prisma db push --accept-data-loss && node scripts/seed.js && next build
```

يعني أي build بيعدّل قاعدة البيانات من غير تأكيد، وممكن يمسح أعمدة. **متشغّلوش على قاعدة فيها بيانات حقيقية من غير نسخة احتياطية**، والأفضل نفصل الـpush عن الـbuild.

## هيكل المشروع

- `app/` — الصفحات: `about`، `admin`، `api` (منها `auth` و`chat`)
- `app/actions` — server actions: `admin.ts`، `cms.ts`، `contact.ts`
- `prisma/schema.prisma` — قاعدة البيانات
- `scripts/ensure-env.js` و`scripts/seed.js` — تجهيز البيئة والبيانات الأولية
- `AGENTS.md` / `CLAUDE.md` — ملاحظات العمل على المشروع

## النشر

- Vercel أو أي استضافة Next.js. اضبط `NEXTAUTH_URL` على الرابط النهائي، و`DATABASE_URL` على قاعدة الإنتاج.
- شغّل `npx prisma migrate deploy` (بعد إنشاء migrations) بدل `db push` في الإنتاج.
