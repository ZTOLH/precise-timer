[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

مُقاييس دقيق، ملف واحد، مُحمول، بدون اعتماد على مكتبات، لقياس الوقت بالملي ثانية على ويندوز. يُمكن تشغيل الملف ببساطة عن طريق النقر المزدوج، ويحتاج فقط إلى الإطار.NET 4.x المدمج.

## الميزات

- عرض بالملي ثانية (HH:MM:SS.mmm) مبني على Stopwatch / QueryPerformanceCounter، يتم التحديث كل 8 مللي ثانية
- بدء / توقف / استئناف بدون فقدان الوقت المُجمّع
- تسجيل أوقات الفترات يُظهر وقت الفاصل ووقت الإجمالي، مع الأحدث في الأعلى
- إعادة التعيين أثناء التوقف؛ يتم حفظ التسجيل تلقائيًا في ملف timer-data.json عند إجراء أي تصرف أو خروج البرنامج

## البدء السريع

احصل على `PreciseTimer.exe` من [الإصدارات](https://github.com/ZTOLH/precise-timer/releases) ثم أعد النقر عليه.
بناء من المصدر باستخدام مُترجم C# المدمج لـ ويندوز (لا حاجة إلى SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
تشغيل التحقق من السلوك: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (يُطبّق `ALL_CHECKS_PASSED`).

## المتطلبات

ويندوز 10 / 11 (32/64 بت) مع إطار.NET 4.x (مُدمج منذ ويندوز 10 1803).

## ملاحظات

- يتم تخزين بيانات الفترات في `timer-data.json` بجانب الملف التنفيذي؛ تجنّب المجلدات غير القابلة للقراءة مثل `C:\Program Files`.
- لا يعمل التوقيت عندما يكون النافذة مغلقة؛ عند إعادة فتح النافذة يُعاد الوقت المُمرّر في حالة التوقف.

## الترخيصات والإئتمانات

[MIT](../../../LICENSE) © ZTOLH

---

لمزيد من التفاصيل، صور الشاشة والوثائق الكاملة، انظر [القراءة الصينية المبسطة الكاملة](../../../README.md)

