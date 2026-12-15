مشروع الشامي – الأعمار والانتهاء والاستخدام (Android APK)

طريقة الرفع إلى GitHub:
1) فك ضغط هذا الملف.
2) ارفع جميع الملفات والمجلدات الموجودة داخله إلى الصفحة الرئيسية (جذر) المستودع، وليس المجلد داخل ZIP.
3) تأكد من ظهور المسار .github/workflows/build-apk.yml.
4) افتح تبويب Actions في GitHub وشغّل Build AlShami APK أو انتظر البناء بعد الرفع.
5) بعد نجاح البناء افتح العملية ثم Artifacts وحمّل AlShami-AgeUsage-APK.

ملف واجهة البرنامج موجود في:
app/src/main/assets/index.html

لا ترفع ملف APK يدوياً؛ GitHub Actions ينشئه ويرفقه كـ Artifact.
