[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Präis Zäit

Eng eenzeg Dateie, portabel, Null-Abhängegkeet Millisekonnen Stopwatch fir Windows.

## Features

- Millisekonnen Display (HH:MM:SS.mmm) mat Stopwatch / QueryPerformanceCounter, all 8 ms aktualiséiert
- Start / Pause / Resum ouni Verloscht vun der Zäit
- Ronn Rekord mat Zwee- a Gesamtzäit, déi lescht Ronn uewen
- Reset während Pause; automatesch spuert zu timer-data.json op Aktiounen an Ausgang

## Schnell Start

Download `PreciseTimer.exe` aus [Releases](https://github.com/ZTOLH/precise-timer/releases) an duebel klickt op et.
Bauen aus der Quell mat dem e-in Windows C# Kompilierer (ni SDK néideg):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Verhalenkontrollen auszeféieren: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (printéiert `ALL_CHECKS_PASSED`).

## D'Erfuerderunge

Windows 10 / 11 (32/64-bit) mat.NET Framework 4.x (Sot Windows 10 1803)

## Notzen

- Lap Daten ginn an `timer-data.json` no bei der exe gespäichert; vermeit nëmmen liesen Dossieren wéi `C:\Program Files`.
- D'Uer geet net wann d'Fënster zou ass; wann een et erëm opmaacht, gëtt déi lescht Zäit an engem Pausestand nees zréck.

## Lizenz & Kreditt

[MIT](../../../LICENSE) © ZTOLH

---

Fir méi Detailer, Screenshots an komplett Dokumentatioun kuckt [FULL Vereinfacht chinesesch README](../../../README.md)

