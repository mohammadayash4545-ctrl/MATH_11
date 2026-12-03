# تطبيق رياضيات ١١ علمي — مشروع Android

هذا مشروع Android Studio يحوّل ملف الاختبار التفاعلي الأصلي إلى تطبيق Android يعمل داخل WebView.

## ما يتضمنه
- ملف الاختبار الأصلي داخل `app/src/main/assets/index.html`.
- دعم JavaScript وعرض RTL.
- تكبير وتصغير الصفحة.
- ربط زر الطباعة بخدمة الطباعة الأصلية في Android.
- يعمل محتوى الاختبار محلياً دون الحاجة إلى استضافة الموقع. قد يحتاج خط Cairo إلى الإنترنت، مع وجود خطوط بديلة محلية في الصفحة.

## إنشاء APK
1. ثبّت Android Studio على الكمبيوتر.
2. افتح مجلد `رياضيات_11_Android_Project` من Android Studio.
3. وافق على تثبيت Android SDK 35 وGradle إذا طُلب ذلك.
4. انتظر اكتمال Gradle Sync.
5. اختر **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
6. سيظهر ملف APK عادةً في:
   `app/build/outputs/apk/debug/app-debug.apk`

## ملاحظة
هذا هو مشروع المصدر الجاهز للبناء، وليس ملف APK مثبتاً بالفعل. بيئة الإنشاء المتاحة هنا لا تحتوي على Android SDK أو Gradle، لذلك لم أتمكن من تجميع APK داخل هذه الجلسة.
