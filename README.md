# ألواني | ALWANI – Kids Coloring App

تطبيق تلوين للأطفال يعمل على الويب وداخل Android WebView.

## المزايا الموجودة
- واجهة عربية ملونة ومتجاوبة مع الهاتف.
- 14 صفحة تلوين مرفقة داخل مجلد `book/`.
- أدوات رسم وتلوين داخل صفحة التطبيق.
- استيراد صورة من الجهاز وحفظ العمل كصورة.
- حفظ بعض بيانات الاستخدام محلياً عبر المتصفح.

## تشغيل نسخة الويب
افتح `index.html` محلياً، أو انشر المستودع باستخدام GitHub Pages: Settings → Pages → Deploy from a branch → `main` → `/ (root)`.

بعد النشر يصبح الرابط عادةً: `https://USERNAME.github.io/REPOSITORY/`

## بناء APK
ارفع المشروع إلى GitHub ثم افتح Actions وشغّل workflow باسم **Build APK**. بعد نجاحه حمّل artifact باسم `alwani-android-apk`.

## بنية المشروع
- `index.html`: واجهة الويب.
- `book/`: رسومات PNG وكتاب PDF.
- `app/src/main/assets/index.html`: نسخة الواجهة المضمّنة داخل Android.
- `MainActivity.java`: غلاف Android WebView.
- `.github/workflows/apk.yml`: بناء APK تلقائياً.

## تنبيه
هذه النسخة تستخدم تخزيناً محلياً على الجهاز؛ لا تحتوي حالياً على حسابات مستخدمين أو مزامنة سحابية أو لوحة تحكم أبوية متصلة بخادم.
