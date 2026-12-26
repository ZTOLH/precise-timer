[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# الوقت المحدد

ساعة توقف واحدة من ملف واحد ، محمولة ، ذات اعتماد صفر في الأثنين لـ Windows. يعمل 11 KB exe على النقر المزدوج ولا يحتاج إلا إلى.NET Framework 4.x المدمجة.

## الميزات

- عرض مليثانية (HH:MM:SS.mmm) يعمل بواسطة Stopwatch / QueryPerformanceCounter ، يتم تحديثه كل 8 سم
- البدء / الإيقاف / استئناف دون فقدان الوقت المتراكم
- تسجيل جولة يظهر كل من وقت الانقسام والوقت الإجمالي، أحدث جولة على القمة
- إعادة ضبط أثناء التوقف؛ حفظ تلقائي إلى timer-data.json على الإجراءات والخروج

## البدء السريع

قم بتنزيل `PreciseTimer.exe` من [إصدارات](https://github.com/ZTOLH/precise-timer/releases) و اضغط عليها مرتين.
قم ببناء من المصدر باستخدام مُحفّز Windows C# المدمج (لا حاجة إلى SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
إجراء فحص السلوك: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (الطباعة `ALL_CHECKS_PASSED`).

## المتطلبات

Windows 10 / 11 (32/64-bit) مع.NET Framework 4.x (مشمولة منذ Windows 10 1803).

## ملاحظات

- يتم تخزين بيانات اللقطة في `timer-data.json` بجانب exe؛ تجنب المجلدات القراءة فقط مثل `C:\Program Files`.
- لا تعمل الساعة بينما تغلق النافذة؛ إعادة فتحها تعيد آخر وقت مضى في حالة توقف.

## الترخيصات والإئتمانات

(ميت) ((زتف0ز) © ZTOLH

---

لمزيد من التفاصيل، صور الشاشة والوثائق الكاملة، انظر [القراءة الصينية المبسطة الكاملة](../../../README.md)

