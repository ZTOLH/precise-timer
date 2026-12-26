[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer — ساعة إيقاف دقيقة بالملي ثانية

ساعة إيقاف ملي ثانية بملف واحد، محمولة، بلا أي اعتماديات على ويندوز. ملف exe بحجم 11 KB يعمل بنقرة مزدوجة ويحتاج فقط إلى .NET Framework 4.x المدمج في النظام.

## المميزات الرئيسية

- عرض الملي ثانية (HH:MM:SS.mmm) المعتمد على Stopwatch / QueryPerformanceCounter، بتحديث كل 8 ms
- بدء / إيقاف مؤقت / استئناف دون فقدان الوقت المتراكم
- تسجيل اللفات يعرض وقت اللفة والوقت الإجمالي معاً، وأحدث لفة في الأعلى
- إعادة ضبط أثناء الإيقاف المؤقت؛ حفظ تلقائي إلى timer-data.json عند كل عملية وعند الإغلاق

## البدء السريع

حمّل `PreciseTimer.exe` من [Releases](https://github.com/ZTOLH/precise-timer/releases) واضغط عليه ضغطاً مزدوجاً.
ابنِ من المصدر باستخدام مترجم C# المدمج في ويندوز (لا حاجة إلى SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
تحقق من السلوك: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (يطبع `ALL_CHECKS_PASSED`).

## متطلبات النظام

ويندوز 10 / 11 (32/64 بت) مع .NET Framework 4.x (مدمج منذ ويندوز 10 1803).

## ملاحظات

- تُحفظ بيانات اللفات في `timer-data.json` بجوار ملف exe؛ تجنب المجلدات للقراءة فقط مثل `C:\Program Files`.
- لا تعمل الساعة أثناء إغلاق النافذة؛ عند إعادة الفتح يستعيد آخر وقت متراكم في حالة إيقاف مؤقت.

---

للتفاصيل الكاملة واللقطات والملاحظات التقنية، راجع [التوثيق الصيني الكامل](../../../README.md)

