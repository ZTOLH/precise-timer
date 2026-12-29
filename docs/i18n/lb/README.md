[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

E einfach-Datei, portabel, zero-Ahängegkeet Millisekunden-Stoppuhr fir Windows. D'11 KB Exe läscht d'Wëssen a d'Klasse, an d'built-in.NET Framework 4.x ass benotzt.

## Features

- Millisekunden-Dei (HH:MM:SS.mmm) baséiert op Stopwatch / QueryPerformanceCounter, aktualiséiert je 8 ms
- Start / Pause / Wiederaufnahme, keng Verluss vun der akkumuléiert Zeit
- Lap-Aufnahme, d'Zäit vun der Split- u. d'Gesamtzeit, neiteste Lap an der Ochse
- Reset wärend Pause; automatisch gespäert an timer-data.json bei Aktionen an Austritt

## Schnell Start

Luedd `PreciseTimer.exe` vun [Releases](https://github.com/ZTOLH/precise-timer/releases) an d'Wëssen d'Exe.
Baue vun der Quelle mat der built-in Windows C# Compiler (keen SDK benotzt):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Auffäerung vun Verhalten: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (druckt `ALL_CHECKS_PASSED`).

## D'Erfuerderunge

Windows 10 / 11 (32/64-bit) mat.NET Framework 4.x (inbäi seit Windows 10 1803).

## Notzen

- Lap-Datén sinn an `timer-data.json` gespäert, d'Exe; vermeide read-only Verzeichnisse wéi `C:\Program Files`.
- D'Uhr läscht wärend der Fenster geschlossen; Wiederaufnahme réischt d'letze verstrichen Zeit an pausiertem Zustand.

## Lizenz & Kreditt

[MIT](../../../LICENSE) © ZTOLH

---

Fir méi Detailer, Screenshots an komplett Dokumentatioun kuckt [FULL Vereinfacht chinesesch README](../../../README.md)

