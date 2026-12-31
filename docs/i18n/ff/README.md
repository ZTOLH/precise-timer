[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ExactTimer

Ɗo fayl go'oto, jaɓɓorgo, jargal miliyaaruuji dow ƴellitaare for Windows. 11 KB exe ɗon hoola e duubel-ɓuli e yiɗi tan.NET Framework 4.x nder suudu.

## Feddeeji

- Miilisecond display (HH:MM:SS.mmm) huwtoreede e Stopwatch / QueryPerformanceCounter, ɓeydiima ko 8 ms
- Fuɗɗita / Pause / Fuliima bee ɓeydaaki wakkati
- Ronde fota dow wakkati e wakkati fuu, ɓooɗugo nder top
- Fedde fuɗɗoraade wakkati mo ɗon halki; jaɓɓorgo masin to timer-data.json dow kuuɗe e wurta

## Fedde fuɗɗam

Download `PreciseTimer.exe` daga [Releases](https://github.com/ZTOLH/precise-timer/releases) nden klikki ɗiɗawal.
Wondira diga fuɗɗoode huutoreeɗo C# nder Windows (ko fayde SDK ko haani):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Fulfulde huutoreeji jokkondiral: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (ɗamɗe `ALL_CHECKS_PASSED`).

## Kootol

Windows 10 / 11 (32/64-bit) bee.NET Framework 4.x (nde hawti diga Windows 10 1803).

## Nootaaji

- Lapp data ɗon jeji nder `timer-data.json` ɓaawo exe; toɗɗaa foodaaje jaajugo tan bana `C:\Program Files`.
- Sahaa ɗon maaki to windoo ɗon maaki; re'uɓɓugo ɗon wardi wakkati ɓaawo nder jam.

## License & Credits

[MIT](../../../LICENSE) © ZTOLH

---

Ngam ɓeydiindi, fotooji e dokimintaaji fuu, ndaaruki [Fulfulde README Chinese Simplified](../../../README.md)

