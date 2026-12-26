[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · **مصرى** · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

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

للتفاصيل الكاملة واللقطات والملاحظات التقنية، راجع [التوثيق الصيني الكامل](README.md)

