[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ئېنىق ۋاقىت بەلگىلەش

Windows ئۈچۈن يەككە ھۆججەتلىك، كۆچمە، ھىچقانداق تايىنىشچانلىقى يوق مىللىسىكۇنتلۇق ۋاقىت سانىغۇچ. 11 كىلو بايتلىق exe قوش چېكىپ ئىجرا قىلىنىدۇ ۋە پەقەت.NET Framework 4.x قا ئېھتىياجلىق بولىدۇ.

## ئالاھىدىلىكلىرى

- مىللى سېكۇنت كۆرسەتكۈچ (HH:MM:SS.mmm) ، ۋاقىت سانىغۇچ / QueryPerformanceCounter بىلەن تەمىنلەيدۇ، ھەر 8ms يېڭىلىنىدۇ
- باشلاش / توختىتىش / قايتا قوزغىتىش
- ئايلانما ۋاقىت ۋە ئومۇمىي ۋاقىتنى كۆرسىتىپ بېرىدىغان ئايلانما خاتىرىسى، ئەڭ يېڭى ئايلانما ئۈستۈنلۈكتە
- توختىتىلغاندا قايتا تەڭشەش؛ ھەركەت ۋە چىقىشتا timer-data.jsonغا ئاپتوماتىك ساقلايدۇ

## تېز باشلىغىن

`PreciseTimer.exe` نى [Releases] (https://github.com/ZTOLH/precise-timer/releases) دىن چۈشۈرۈپ ئىككى قېتىم چېكىڭ.
Windows C# تەرجىمە دېتالىدىن پايدىلىنىپ مەنبەدىن ياساش (SDK لازىم ئەمەس):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
ئادەت تەكشۈرۈشنى ئىجرا قىلىڭ: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED` نى بېسىپ چىقىرىدۇ).

## تەلىپى

Windows 10 / 11 (32/64-bit) بىلەن.NET Framework 4.x (Windows 10 1803 دىن باشلاپ قوشۇلغان).

## خاتىرە

- `timer-data.json` نىڭ يېنىدا توپتىكى مەلۇماتلار ساقلىنىدۇ. `C:\Program Files` قاتارلىق ئوقۇشقا مەنسۇپ بولغان قىسقۇچلاردىن ساقلىنىڭلار.
- دېرىزىنىڭ يېپىق ھالىتىدە سائەتنىڭ ئىشلىتىلىشى يوق، قايتا ئېچىش ئاخىرقى ۋاقىتنى ئەسلىگە كەلتۈرىدۇ.

## ئىجازەت ۋە كىرىم

[MIT]{LICENSE) © زىتولخ

---

تەپسىلىي ئۇچۇرلار، ئېكران سۈرەتلىرى ۋە تولۇق دوكلاتسىيەگە [ئاددىيلاشتۇرۇلغان خەنزۇچە ئوقۇش](../../../README.md)

