[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

En filfria, portabel millisekundstoppur utan beroenden för Windows. Den 11 KB stora exe-filen startas med dubbelklick och behöver bara den inbyggda .NET Framework 4.x.

## Huvudfunktioner

- Millisekundvisning (HH:MM:SS.mmm) driven av Stopwatch / QueryPerformanceCounter, uppdateras var 8 ms
- Start / Pausa / Återuppta utan förlust av ackumulerad tid
- Varvregistrering med både deltid och totaltid, senaste varvet överst
- Återställning under paus; automatisk sparning till timer-data.json vid åtgärder och avstängning

## Snabbstart

Ladda ned `PreciseTimer.exe` från [Releases](https://github.com/ZTOLH/precise-timer/releases) och dubbelklicka.
Bygg från källkoden med Windows inbyggda C#-kompilator (ingen SDK behövs):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Kör beteendekontroller: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (skriver ut `ALL_CHECKS_PASSED`).

## Systemkrav

Windows 10 / 11 (32/64-bitar) med .NET Framework 4.x (ingår sedan Windows 10 1803).

## Anteckningar

- Varvdata sparas i `timer-data.json` bredvid exe-filen; undvik skrivskyddade mappar som `C:\Program Files`.
- Klockan går inte medan fönstret är stängt; vid omöppning återställs senast förflutna tid i pausat läge.

## Licens och erkännanden

[MIT](../../../LICENSE) © ZTOLH

---

Alla detaljer, skärmbilder och tekniska anteckningar finns i [Fullständig kinesisk dokumentation](../../../README.md)

