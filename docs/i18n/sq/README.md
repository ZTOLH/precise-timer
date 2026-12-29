[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Një timer i përbërë nga një fajl, i përdorshëm, me dependenca zero në millisekonda për Windows. Ekseti i 11 KB funksionon me çift-klik dhe kërkon vetëm Frameworkin.NET 4.x të përbërë.

## Karakteristikat

- Shfaqja e millisekondave (HH:MM:SS.mmm) nga Stopwatch / QueryPerformanceCounter, aktualizohet çdo 8 ms
- Starto / Pauso / Përfundim pa humbje të kohës së përshtatshme
- Regjistrimi i kohës së përshtatshme tregon kohën e përshtatshme dhe kohën totale, me një lap më të vërtetë në të sipër
- Riktheje gjatë pausimit; ruhet automatikisht në timer-data.json gjatë veprimeve dhe duke shkruar

## Filloni shpejt

Hyni `PreciseTimer.exe` nga [Lëndime](https://github.com/ZTOLH/precise-timer/releases) dhe çift-klikoni atë.
Krijoni nga origjinali duke përdorur kompilatorin e C# të Windows-it (nuk është e nevojshme SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Kryej kontrollin e veprimeve: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (shfaq `ALL_CHECKS_PASSED`).

## Kërkesat

Windows 10 / 11 (32/64 bit) me.NET Framework 4.x (përfshirë nga Windows 10 1803).

## Notat

- Dëshmita e kohës së përshtatshme është ruajtur në `timer-data.json` gjatë eksetit; evitoni folderë me të dhëna të përfshira si `C:\Program Files`.
- Orari nuk funksionon kur fusha është mbyllur; rikthimi i tij restauron kohën e kaluar në vërtetë në stafin e pausimit.

## Licenca & Kredite

[MIT](../../../LICENSE) © ZTOLH

---

Për më shumë detaje, fotografi të ekranit dhe dokumentim të plotë, shihni [README e plotë i Shqipërisë së Shqipshme](../../../README.md)

