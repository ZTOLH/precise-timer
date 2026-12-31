[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Wattam limtol je ɗon mari file go'o, je je jeɓɓaama, je wala ko je tokkata. 11 KB exe ɗon huwi be double-click e ɗon yiɗi.NET Framework 4.x je nder maɓɓaaɗum tan.

## Feddeeji

- Millisecond display (HH:MM:SS.mmm) je ɗon mari kuje Stopwatch / QueryPerformanceCounter, je ɗon laɓɓina kala 8 ms
- Fuɗɗorgo / Pause / Resume be walaa majjugo wakkati
- Wartol lap je ɗon sappina wakkatiiji ɗiɗi e wakkere fuu, lap ɓaawo ha dow
- Reset to ɗum ɗon haa dabare; auto-saves to timer-data.json on kuuɗe be dambugal

## Fedde fuɗɗam

Download `PreciseTimer.exe` diga [Releases](https://github.com/ZTOLH/precise-timer/releases) e double-click dow ma.
Wurtinugo diga aslu gal naftira be Windows C# compiler (wala SDK je mari haaje):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Lartin lartolji kuuɗe: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (waɗata `ALL_CHECKS_PASSED`).

## Kootol

Windows 10 / 11 (32/64-bit) be.NET Framework 4.x (nga hawti diga Windows 10 1803).

## Nootaaji

- Bayanu lap ɗon ɗo taska ha `timer-data.json` ha ɓaawo exe; acca bindolji je jangugo tan bana `C:\Program Files`.
- Wakkere man ɗon laara to window maɓɓiti; fuɗɗugo maɓɓitugo ɗon mo " ita wakkere je timmi ha les.

## License & Credits

[MIT](../../../LICENSE) © ZTOLH

---

Ngam ɓeydiindi, fotooji e dokimintaaji fuu, ndaaruki [Fulfulde README Chinese Simplified](../../../README.md)

