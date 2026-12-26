[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

مکمل تفصیلات، اسکرین شاٹس اور تکنیکی معلومات کے لیے دیکھیں [مکمل چینی دستاویزات](../../../README.md)

