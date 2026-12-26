[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · **لہندا پنجابی** · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# PreciseTimer — ملی سیکنڈ دا درست ٹائمر

ونڈوز واسطے اک ہی فائل، پورٹیبل، بنا کسے انحصار دے ملی سیکنڈ سٹاپ واچ۔ 11 KB دا exe دُگلا کلیک کرن نال چلدا اے تے صرف سسٹم وچ موجود .NET Framework 4.x دی لوڑ ہُندی اے۔

## اہم خصوصیتاں

- Stopwatch / QueryPerformanceCounter اُتے مبنی ملی سیکنڈ ڈسپلے (HH:MM:SS.mmm)، ہر 8 ms وچ تازا
- شروع / روکو / مڑ شروع؛ روکن مگروں جمع ہويا وقت ضائع نئیں ہُندا
- لیپ ریکارڈ وچ سپلٹ وقت تے کل وقت دونے دکھدا اے، نواں لیپ سبتوں اُتے
- روکی ہوئی حالت وچ ری سیٹ؛ ہر عمل تے بند کرن ویلے timer-data.json وچ آپے محفوظ

## جلدی شروعات

[Releases](https://github.com/ZTOLH/precise-timer/releases) توں `PreciseTimer.exe` ڈاؤن لوڈ کرو تے دُگلا کلیک کرو۔
ونڈوز دے اندرونی C# کمپائلر نال سورس بݨاؤ (SDK دی لوڑ نئیں):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
چال چلن دی جانچ: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (`ALL_CHECKS_PASSED` چھاپدا اے)۔

## سسٹم دیاں لوڑاں

.NET Framework 4.x نال ونڈوز 10 / 11 (32/64 بٹ؛ ونڈوز 10 1803 توں اندرونی)۔

## نوٹس

- لیپ ڈیٹا exe دے نال `timer-data.json` وچ رہندا اے؛ `C:\Program Files` جیہے صرف پڑھن والے فولڈر توں بچو۔
- ونڈو بند رہن اُتے گھڑی نئیں چلدی؛ مڑ کھولن اُتے آخری جمع وقت روکی ہوئی حالت وچ واپس آؤندا اے۔

---

مکمل تفصیل، سکرین شاٹ تے تکنیکی نوٹس واسطے ویکھو [مکمل چینی دستاویزات](README.md)

