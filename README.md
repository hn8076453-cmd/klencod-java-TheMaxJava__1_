# TheMax Themes — Android Native Java

هذه نسخة Android Native مستقلة بلغة Java من تطبيق TheMax Themes. افتح المجلد في Android Studio ثم انتظر مزامنة Gradle.

## المزايا

- واجهة عربية داكنة حديثة.
- اختيار ملفات `.xth` و`.zth` عبر Android DocumentsUI.
- مكتبة محلية محفوظة في SharedPreferences.
- شاشة تفاصيل وحذف الثيم.
- تثبيت فعلي بدون Shizuku أو Root: يختار المستخدم مجلد الثيمات عبر Storage Access Framework، ثم ينسخ التطبيق الملف إليه.

## البناء

ثبّت Android Studio مع Android SDK 35 وJDK 17 أو أحدث، ثم افتح مجلد المشروع. من Android Studio اختر **Build > Build APK(s)**. يمكن أيضًا تشغيل `./gradlew assembleDebug` بعد إضافة Gradle Wrapper من Android Studio.

ملاحظة: بيئة إنشاء المشروع الحالية لا تحتوي Android SDK، لذلك تم تسليم مشروع Java كاملًا ولم يتم توليد APK داخل هذه الجلسة.
