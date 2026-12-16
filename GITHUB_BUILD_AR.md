

## بناء APK عبر GitHub Actions من الهاتف
1. ارفع محتويات هذا المشروع إلى مستودع GitHub جديد، مع إبقاء مجلد `kwgt_studio_work` في الجذر.
2. افتح تبويب Actions في المستودع وفعّل GitHub Actions إذا طُلب ذلك.
3. شغّل سير العمل `Build KWGT Studio APK` من زر Run workflow، أو ادفع commit إلى main.
4. بعد نجاح التشغيل افتح صفحة التشغيل، ثم Artifacts، ونزّل `KWGT-Studio-debug-APK`.
5. فك ضغط ملف Artifact لتحصل على `app-debug.apk`، ثم ثبّته على هاتفك.

هذا سير عمل لإنتاج نسخة Debug للتجربة؛ نجاح البناء لا يعني أن كل خصائص التطبيق اختُبرت على جهاز فعلي.
