# Quality Dashboard — Web Version (Source Code)

## الهدف | Purpose
هذا المجلد يحتوي الكود المصدري الكامل للداشبورد الإلكترونية لمنظومة متابعة الجودة — كلية الريان الوطنية للتمريض (2026–2027).
This folder contains the full source code of the web Quality Monitoring Dashboard — Al-Rayan National College of Nursing (2026–2027).

## المتطلبات | Requirements
- Node.js 20+ (or Bun 1.1+)

## التشغيل المحلي | Run locally
```bash
npm install        # أو: bun install
npm run dev        # ثم افتح http://localhost:3000
```

## البناء للإنتاج | Production build
```bash
npm run build
npm start          # يشغّل السيرفر على البورت 3000
```

## الاستضافة على الإنترنت | Deploy online (مجاني)
أسهل طريقة: **Vercel** (الشركة المطوِّرة لـ Next.js)
1. ارفع هذا المجلد إلى حسابك على GitHub.
2. من vercel.com → New Project → اختر المستودع → Deploy.
3. ستحصل على رابط دائم مثل: `https://quality-dashboard-yourcollege.vercel.app`

بديل: أي سيرفر داخلي بالكلية يشغّل Node.js بنفس أوامر البناء أعلاه.

## تحديث البيانات | Updating data

**الطريقة الأسهل (بدون برمجة):** زر **"Update from Excel"** أعلى الداشبورد.
افتحي الموقع، اضغطي الزر، اختاري ملف الإكسل المعدّل — الداشبورد تقرأه داخل المتصفح وتحدّث كل المؤشرات فوراً (البطاقات، الرسوم، الجداول، قائمة المتأخرات). تُحفظ البيانات في متصفحك، فتبقى ظاهرة عند إعادة فتح الرابط من نفس الجهاز حتى بعد تحديث ملف جديد. زر **Reset** يعيد البيانات الأصلية المرفقة.

ملاحظات:
- استخدمي نفس ملف الإكسل الرئيسي دون تغيير أسماء الأوراق (Master Action Log · Traceability Matrix · KPI Tracker · Units & Committees Monitoring · Course File Components).
- إضافة صفوف جديدة تعمل تلقائياً؛ تغيير بنية الأوراق (حذف/نقل أعمدة) قد يتطلب تحديث الكود.
- التحديث يظهر على جهازك أنتِ (كل متصفح يقرأ الملف الذي يرفعه). لو أردتِ رفعة واحدة تظهر للجميع، يلزم إضافة خادم وقاعدة بيانات لاحقاً.

البيانات المرفقة افتراضياً مصدرها `src/lib/tracker-data.json` (تُولَّد من الإكسل بـ `scripts/gen_web_data.py`).

## البنية | Structure
```
src/app/page.tsx            → الصفحة الرئيسية (الداشبورد)
src/components/dashboard/   → مكونات البطاقات والجداول والرسوم
src/lib/tracker-data.json   → البيانات (تُحدَّث من الإكسل)
src/lib/tracker.ts          → دوال معالجة المؤشرات والنسب
```
