[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Një kronometër me një skedar të vetëm, i lëvizshëm dhe pa varësi prej asnjë milisekonde për Windows.

## Karakteristikat

- Ekrani i milisekundit (HH:MM:SS.mmm) i fuqizuar nga Stopwatch / QueryPerformanceCounter, rifreskohet çdo 8 ms
- Fillimi / Pauzë / Ripërtëritja pa humbje të kohës së akumuluar
- Regjistrimi i qarkut që tregon kohën e ndarë dhe kohën totale, qarku më i ri në krye
- Rivendosni kur jeni në pauzë; ruan automatikisht në timer-data.json për veprimet dhe daljen

## Filloni shpejt

Shkarko `PreciseTimer.exe` nga [Releases] ((https://github.com/ZTOLH/precise-timer/releases) dhe klikoni dy herë.
Ndërtoni nga burimi duke përdorur përpiluesin e integruar të Windows C # (nuk kërkohet SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Ekzekutoni kontrolle të sjelljes: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (prints `ALL_CHECKS_PASSED`).

## Kërkesat

Windows 10 / 11 (32/64-bit) me.NET Framework 4.x (i përfshirë që nga Windows 10 1803).

## Notat

- Të dhënat e shëtitjes ruhen në `timer-data.json` pranë exe; shmangni dosjet vetëm për lexim si `C:\Program Files`.
- Ora nuk funksionon kur dritarja është e mbyllur; rihapja rikthen kohën e fundit të kaluar në gjendje pauzë.

## Licenca & Kredite

[MIT](../../../LICENSE) © ZTOLH

---

Për më shumë detaje, fotografi të ekranit dhe dokumentim të plotë, shihni [README e plotë i Shqipërisë së Shqipshme](../../../README.md)

