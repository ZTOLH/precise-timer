[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Koode go'o, je ɗon jaɓa, je wala ɗooftaaki milisekudeji do Windows. 11 KB exe ɗon huwi ha double-click e yiɗi tan.NET Framework 4.x je nder maadi.

## Feddeeji

- Millisecond display (HH:MM:SS.mmm) je ɗon mari kuje Stopwatch / QueryPerformanceCounter, je ɗon laɓɓina kala 8 ms
- Fuɗɗorgo/Pause/Resume be walaa majjugo wakkati
- Wurtinol lap je ɗon sappina wakkatiiji ɗiɗi e wakkati fuu, lap ɓurɗawre ha dow
- Reset ha wakkatiiji; auto-saves to timer-data.json ha kuuɗe be wurta

## Fedde fuɗɗam

Download `PreciseTimer.exe` diga [Releases](https://github.com/ZTOLH/precise-timer/releases) e double-click dow ma.
Wurtinugo diga asngol gal Windows C# compiler (wala SDK je mari haaje):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Lollinugo dabareji lartol: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (waɗata `ALL_CHECKS_PASSED`).

## Kootol

Windows 10 / 11 (32/64-bit) be.NET Framework 4.x (nga hawti diga Windows 10 1803).

## Nootaaji

- Lappolji lap ɗon taska ha `timer-data.json` ha ɓaawo exe; acca jaangirde je janginol tan bana `C:\Program Files`.
- Wakkere man fuɗɗitataa to dammugal maɓɓiti; maɓɓol je ɗon fuɗɗita wakkere timmiinde ha nder wakkere darniinde.

## License & Credits

[MIT](../../../LICENSE) © ZTOLH

---

Ngam ɓeydiindi, fotooji e dokimintaaji fuu, ndaaruki [Fulfulde README Chinese Simplified](../../../README.md)

