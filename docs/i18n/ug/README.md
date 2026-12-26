[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# توغرا ۋاقىت

بىر ھۆججەت، كۆچمە، سېلىنما مائىلىسىكۇنتلىق توققۇچ Windows. 11 KB exe ئىككى قېتىم بېسىپ ئىشلىتىلىدۇ ۋە پەقەت ئىچكىرىلىتىلگەن.NET Framework 4.x لازىم

## ئالاھىدىلىكلىرى

- مىللىسەكۇندىلىك كۆرۈنۈش (HH:MM:SS.mmm) Stopwatch / QueryPerformanceCounter بىلەن قوللىنىلىدۇ، ھەر 8 مىنۇتتا بىر يېڭىلىنىدۇ
- باشلى / توختىتىش / يىغىندىلانغان ۋاقىتنىڭ زىيانسىز داۋاملىشىشى
- توپ ۋە ئومۇمىي ۋاقىتنى كۆرسىتىپ بېرىدىغان مۇسابىقە خاتىرىسى، ئەڭ يېڭى مۇسابىقىنىڭ ئۈستۈنلۈك
- توختىتىلغان ۋاقىتتا ئەسلىگە كەلتۈرۈش؛ ھەرىكەتتە ۋە چىقىشتا ۋاقىت بەلگىلەش-data.json غا ئاپتوماتىك ساقلايدۇ

## تېز باشلىغىن

[https://github.com/ZTOLH/precise-timer/releases] نىڭ `PreciseTimer.exe` نۇسخىسىنى چۈشۈرۈپ، ئۇلىنىشنى قوشنى بېسىپ كىرىڭ.
Windows C# كومپىلىتىرنى ئىشلىتىپ مەنبەدىن ياساش (SDK لازىم ئەمەس):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
سلوك تەكشۈرۈشنى ئېلىپ بار: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED` نى بېسىپ چىقىدۇ).

## تەلىپى

.NET Framework 4.x بىلەن Windows 10 / 11 (32/64-bit) (Windows 10 1803 دىن باشلاپ كىرگۈزۈلگەن).

## خاتىرە

- `timer-data.json` نىڭ يېنىدا توپتىكى مەلۇماتلار ساقلىنىدۇ. `C:\Program Files` قاتارلىق ئوقۇشقا مەنسۇپ بولغان قىسقۇچلاردىن ساقلىنىڭلار.
- كۆزنىكى تاقىۋېتىلگەن ۋاقىتتا سائەت ھەرىكەت قىلمايدۇ، قايتا ئېچىلىش ئاخىرقى ۋاقىتنى توختىتىپ قويىدۇ.

## ئىجازەت ۋە كىرىم

[MIT](../../../LICENSE) © ZTOLH

---

تەپسىلىي ئۇچۇرلار، ئېكران سۈرەتلىرى ۋە تولۇق دوكلاتسىيەگە [ئاددىيلاشتۇرۇلغان خەنزۇچە ئوقۇش](../../../README.md)

