# تحويل فحصي إلى تطبيق أندرويد مستقل

1. أنشئ حساباً مجانياً على github.com (إن لم يكن لديك).
2. اضغط New repository، سمّه fahsi-app، ثم Create repository.
3. اضغط "uploading an existing file" وارفع **كل محتويات** هذا المجلد (بما فيها المجلد المخفي .github) ثم Commit changes.
4. افتح تبويب Actions ← Build APK ← Run workflow.
5. بعد 5–8 دقائق افتح التشغيل المكتمل ← Artifacts ← حمّل fahsi-apk، وفك الضغط لتجد app-debug.apk.
6. انقله إلى الهاتف وثبّته (فعّل "السماح بالتثبيت من مصادر غير معروفة").

لتعديل التطبيق لاحقاً: غيّر www/index.html في المستودع وأعد تشغيل الخطوة 4.
