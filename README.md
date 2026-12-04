# يومي — صفحة التحميل

صفحة واحدة ثابتة (static) بشكل صفحة متجر Google Play، عربية و RTL، من غير أي خدمة مدفوعة أو تتبع أو CDN.

## الملفات

```
index.html      الصفحة
version.json    الإصدار المنشور (التطبيق بيقرأه عند الفتح ويطلع بانر التحديث)
assets/         الأيقونة ولقطات الشاشة (webp + png)
.nojekyll       عشان GitHub Pages ينشر الملفات زي ما هي
```

## القيم اللي بتتغير قبل النشر

كلها في مكان واحد:

1. `index.html` — أول `<script>` في `<body>`:
   - `YAWMI_PACKAGE = "com.yawmi.app"` (اسم الحزمة، ثابت)
   - `YAWMI_APK_URL = "https://example.com/yawmi.apk"` ← **لازم يتغير** لرابط ملف الـ APK النهائي
2. `version.json`:
   - `downloadUrl` لازم يبقى نفس رابط الـ APK
   - `versionCode` و `versionName` هما الإصدار المنشور، وأي إصدار جديد بيتغير هنا وبس

كمان في `index.html` جدول "بيانات التطبيق" فيه ٣ قيم لسه فاضية (الحجم، تاريخ التحديث، إصدار أندرويد المطلوب) بتتكتب لما ملف الـ APK يبقى جاهز.

## النشر على GitHub Pages (حساب yawmiweb)

المسار المطلوب: `https://yawmiweb.github.io/yawmi/`

1. اعمل repository باسم `yawmi` في حساب `yawmiweb`.
2. ارفع محتويات المجلد ده زي ما هي (مش المجلد نفسه) في الـ root.
3. Settings → Pages → Source: Deploy from a branch → Branch: `main` / folder: `/ (root)` → Save.
4. بعد دقيقة الصفحة بتبقى على `https://yawmiweb.github.io/yawmi/`.

كل المسارات في الصفحة نسبية (`assets/...`)، فالنشر تحت `/yawmi/` بيشتغل من غير أي تعديل.

## ملف الـ APK

حط الملف في نفس المجلد باسم `yawmi.apk`، ويبقى رابطه `https://yawmiweb.github.io/yawmi/yawmi.apk`.

لازم السيرفر يرجّع الملف بنوع `application/vnd.android.package-archive` عشان أندرويد يفتح مثبّت الحزمة على طول. اتأكد بعد النشر بـ:

```
curl -sI https://yawmiweb.github.io/yawmi/yawmi.apk | grep -i content-type
```

لو رجع `application/octet-stream`، المتصفح هينزّل الملف عادي بس ممكن ميفتحش المثبّت تلقائيًا.

## سلوك زر التثبيت

- على أندرويد: الرابط بيتحول لـ `intent://#Intent;package=com.yawmi.app;S.browser_fallback_url=<APK>;end`
  - لو التطبيق متثبت: بيفتحه
  - لو مش متثبت: بينزّل الـ APK من `browser_fallback_url`
- على أي جهاز تاني (كمبيوتر أو غير أندرويد): الرابط بيفضل على ملف الـ APK مباشرة.
- الصفحة مش بتعرف إصدار التطبيق المثبت، فالتحديث بيتحدد جوه التطبيق نفسه من `version.json`، مش من الصفحة.
