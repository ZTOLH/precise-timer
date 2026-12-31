[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Eng eenzeg Datei, portabel, Null-Ofhängegkeet Millisekonnen Stopwatch fir Windows. Den 11 KB exe leeft op Duebelklick a brauch nëmmen den agebaute.NET Framework 4.x.

## Features

- Millisekonne Display (HH:MM:SS.mmm) ugedriwwen duerch Stopwatch / QueryPerformanceCounter, erfrëscht all 8 ms
- Start / Paus / Resume ouni Verloscht vun der accumuléierter Zäit
- Ronn Opnam weist souwuel Spaltzäit wéi och Gesamtzäit, déi neist Ronn uewen
- Reset während Paus; auto-späichert op Timer-data.json op Aktiounen an Sortie

## Schnell Start

Luet `PreciseTimer.exe` vun [Releases] (https://github.com/ZTOLH/precise-timer/releases) erof an duebelklickt op.
Build aus Quell mat dem agebaute Windows C # Compiler (keng SDK erfuerderlech):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Lafen Verhalenskontrollen: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (dréckt `ALL_CHECKS_PASSED`).

## D'Erfuerderunge

Windows 10/11 (32/64-Bit) mat.NET Framework 4.x (zënter Windows 10 1803 abegraff).

## Notzen

- Ronn Daten sinn an `timer-data.json` nieft der exe gespäichert; vermeit nëmmen liest Ordner wéi `C:\Program Files`.
- D'Auer leeft net wann d'Fënster zou ass; Reouverture restauréiert déi lescht vergaangen Zäit am Pausen Zoustand.

## Lizenz & Kreditt

[MIT](../../../LICENSE) © ZTOLH

---

Fir méi Detailer, Screenshots an komplett Dokumentatioun kuckt [FULL Vereinfacht chinesesch README](../../../README.md)

