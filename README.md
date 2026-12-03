# تحويل الموقع لـ APK

الموقع كله جوه: app/src/main/assets/htdocs
ملفات الـ PDF تتحط في: app/src/main/assets/htdocs/pdfs/<id-المادة>/<id-المحاضرة>.pdf
(نفس نظام الموقع بالظبط، بس لازم تتحط قبل ما تبني الـ APK)

## الطريقة 1: GitHub (من غير ما تنزل حاجة)
1. اعمل repo جديد على github.com وارفع محتوى المجلد ده كله (الملفات مباشرة، مش جوه مجلد تاني).
2. افتح تبويب Actions -> Build APK -> استنى لحد ما يخلص (3-5 دقايق).
3. جوه الـ run هتلاقي Artifact اسمه NursingApp-apk، نزّله وفك الضغط هتلاقي app-debug.apk.

## الطريقة 2: Android Studio
افتح المجلد كمشروع، استنى الـ Sync، وبعدين Build -> Build APK(s).
الملف بيطلع في app/build/outputs/apk/debug/app-debug.apk
