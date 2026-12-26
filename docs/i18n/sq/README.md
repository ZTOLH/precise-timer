[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Një orë e ndaluar me një skedar, të ngarkuar, zero-dependence millisecond për Windows. 11 KB exe funksionon me dy klik dhe ka nevojë vetëm për të ndërtuar në.NET Framework 4.x.

## Karakteristikat

- Display millisekund (HH:MM:SS.mmm) i fuqizuar nga Stopwatch / QueryPerformanceCounter, e rinovuar çdo 8 ms
- Filloni / Pauzoni / Rifillojeni pa humbje të kohës së grumbulluar
- Regjistrimi i rrotës që tregon të dy kohën e ndarjes dhe totalin e kohës, rrota më e re në krye
- Rreset ndërsa është i ndalur; automete ruajtje në timer-data.json mbi veprimet dhe daljen

## Filloni shpejt

Shkarko `PreciseTimer.exe` nga [Reliases](https://github.com/ZTOLH/precise-timer/releases) dhe klikoni dy herë.
Ndërtoni nga burimi duke përdorur kompilatorin e integruar të Windows C # (nuk kërkohet SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Shërbo kontrolle të sjelljes: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (prints `ALL_CHECKS_PASSED`).

## Kërkesat

Windows 10 / 11 (32/64-bit) me.NET Framework 4.x (i përfshirë që nga Windows 10 1803).

## Notat

- Të dhënat e lap-it ruhen në `timer-data.json` pranë exe; shmangni dosjet vetëm të lexuara si `C:\Program Files`.
- Koha nuk funksionon kur dritarja është e mbyllur; rihapja rikthehet kohën e kaluar në gjendje të ndërprerë.

## Licenca & Kredite

[MIT](../../../LICENSE) © ZTOLH

---

Për më shumë detaje, fotografi të ekranit dhe dokumentim të plotë, shihni [README e plotë i Shqipërisë së Shqipshme](../../../README.md)

