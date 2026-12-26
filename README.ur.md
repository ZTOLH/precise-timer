[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · **اردو** · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# PreciseTimer — درست ملی سیکنڈ ٹائمر

ونڈوز کے لیے سنگل فائل، پورٹیبل، بغیر کسی انحصار کے ملی سیکنڈ اسٹاپ واچ۔ 11 KB کا exe ڈبل کلک پر چلتا ہے اور صرف سسٹم کے اندر موجود .NET Framework 4.x درکار ہے۔

## اہم خصوصیات

- Stopwatch / QueryPerformanceCounter پر مبنی ملی سیکنڈ نمائش (HH:MM:SS.mmm)، ہر 8 ms میں تازہ
- شروع / روکیں / دوبارہ شروع؛ روکنے کے بعد جمع شدہ وقت ضائع نہیں ہوتا
- لیپ ریکارڈ میں اسپلٹ وقت اور کل وقت دونوں دکھتے ہیں، تازہ ترین لیپ سب سے اوپر
- روکی ہوئی حالت میں ری سیٹ؛ ہر کارروائی اور بند ہوتے وقت timer-data.json میں خودکار محفوظ

## فوری آغاز

[Releases](https://github.com/ZTOLH/precise-timer/releases) سے `PreciseTimer.exe` ڈاؤن لوڈ کریں اور ڈبل کلک کریں۔
ونڈوز کے اندرونی C# کمپائلر سے سورس بنائیں (SDK درکار نہیں):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
رویہ جانچیں: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (`ALL_CHECKS_PASSED` چھاپتا ہے)۔

## سسٹم کی ضروریات

ونڈوز 10 / 11 (32/64 بٹ)، .NET Framework 4.x کے ساتھ (ونڈوز 10 1803 سے اندرونی)۔

## نوٹس

- لیپ ڈیٹا exe کے ساتھ `timer-data.json` میں محفوظ ہوتا ہے؛ `C:\Program Files` جیسے صرف پڑھنے والے فولڈرز سے بچیں۔
- ونڈو بند رہنے پر گھڑی نہیں چلتی؛ دوبارہ کھولنے پر آخری جمع شدہ وقت روکی ہوئی حالت میں واپس آتا ہے۔

---

مکمل تفصیلات، اسکرین شاٹس اور تکنیکی معلومات کے لیے دیکھیں [مکمل چینی دستاویزات](README.md)

