[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# توقيت دقيق

ملف واحد ، محمولة ، ساعة توقيت ملي ثانية لا تعتمد على صفر لنظام التشغيل ويندوز. يشتغل 11 كيلو بايت في النسخة المزدوجة ولا يحتاج إلا إلى.NET Framework 4.x المدمج.

## الميزات

- عرض ملي ثانية (HH:MM:SS.mmm) مدعوم من ساعة توقف / QueryPerformanceCounter ، يتم تحديثه كل 8 ms
- بدء / إيقاف / استئناف دون فقدان الوقت المتراكم
- تسجيل الجولة يظهر كل من وقت الانقسام والوقت الإجمالي ، أحدث جولة في الأعلى
- إعادة تعيين أثناء التوقف عن العمل؛ يحفظ تلقائيا إلى timer-data.json على الإجراءات والخروج

## البدء السريع

قم بتنزيل `PreciseTimer.exe` من [Releases](https://github.com/ZTOLH/precise-timer/releases) ثم انقر عليه مرتين.
بناء من المصدر باستخدام المترجم C # المدمج في Windows (لا يتطلب SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
قم بإجراء فحص السلوك: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (طبعات `ALL_CHECKS_PASSED`).

## المتطلبات

ويندوز 10 / 11 (32/64 بت) مع.NET Framework 4.x (تتضمن منذ ويندوز10 1803).

## ملاحظات

- يتم تخزين بيانات الجولة في `timer-data.json` بجانب exe؛ تجنب مجلدات القراءة فقط مثل `C:\Program Files`.
- لا تعمل الساعة أثناء إغلاق النافذة ؛ إعادة فتحها تستعيد آخر وقت مضى في حالة التوقف.

## الترخيصات والإئتمانات

[MIT](../../../LICENSE) © ZTOLH

---

لمزيد من التفاصيل، صور الشاشة والوثائق الكاملة، انظر [القراءة الصينية المبسطة الكاملة](../../../README.md)

