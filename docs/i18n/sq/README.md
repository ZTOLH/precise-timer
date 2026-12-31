[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Një kronometër me një skedar të vetëm, portativ, me varësi zero milisekonda për Windows. Exe 11 KB funksionon me klikim të dyfishtë dhe ka nevojë vetëm për.NET Framework 4.x të integruar.

## Karakteristikat

- Ekrani milisekonda (HH:MM:SS.mmm) i mundësuar nga Stopwatch / QueryPerformanceCounter, rifreskohet çdo 8 ms
- Fillimi / Ndalimi / Rifillimi pa humbje të kohës së grumbulluar
- Regjistrimi i xhiros që tregon si kohën e ndarjes ashtu edhe kohën totale, xhiron më i ri sipër
- Rivendos kur është në pauzë; ruan automatikisht në timer-data.json mbi veprimet dhe daljen

## Filloni shpejt

Shkarkoni `PreciseTimer.exe` nga [Releases](https://github.com/ZTOLH/precise-timer/releases) dhe klikoni dy herë mbi të.
Ndërtoni nga burimi duke përdorur përpiluesin e integruar të Windows C# (nuk kërkohet SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Kryeni kontrollet e sjelljes: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (printon `ALL_CHECKS_PASSED`).

## Kërkesat

Windows 10 / 11 (32/64-bit) me.NET Framework 4.x (përfshirë që nga Windows 10 1803).

## Notat

- Të dhënat e xhiros ruhen në `timer-data.json` pranë exe; shmangni dosjet vetëm për lexim si `C:\Program Files`.
- Ora nuk funksionon kur dritarja është e mbyllur; rihapja rikthen kohën e fundit të kaluar në gjendje të ndërprerë.

## Licenca & Kredite

[MIT](../../../LICENSE) © ZTOLH

---

Për më shumë detaje, fotografi të ekranit dhe dokumentim të plotë, shihni [README e plotë i Shqipërisë së Shqipshme](../../../README.md)

