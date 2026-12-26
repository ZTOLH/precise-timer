[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

En enkeltfil, portabel millisekundstoppklokke uten avhengigheter for Windows. Den 11 KB store exe-filen startes med dobbeltklikk og krever bare den innebygde .NET Framework 4.x.

## Hovedfunksjoner

- Millisekundvisning (HH:MM:SS.mmm) drevet av Stopwatch / QueryPerformanceCounter, oppdateres hvert 8. ms
- Start / Pause / Fortsett uten tap av akkumulert tid
- Runderegistrering med både deltid og totaltid, nyeste runde øverst
- Nullstill under pause; automatisk lagring til timer-data.json ved handlinger og avslutning

## Hurtigstart

Last ned `PreciseTimer.exe` fra [Releases](https://github.com/ZTOLH/precise-timer/releases) og dobbeltklikk.
Bygg fra kildekoden med Windows' innebygde C#-kompilator (ingen SDK nødvendig):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Kjør atferdskontroller: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (skriver ut `ALL_CHECKS_PASSED`).

## Systemkrav

Windows 10 / 11 (32/64-bit) med .NET Framework 4.x (innebygd siden Windows 10 1803).

## Merknader

- Rundedata lagres i `timer-data.json` ved siden av exe-filen; unngå skrivebeskyttede mapper som `C:\Program Files`.
- Klokken går ikke mens vinduet er lukket; ved gjenåpning gjenopprettes siste forløpne tid i pauset tilstand.

## Lisens og kredittering

[MIT](../../../LICENSE) © ZTOLH

---

Alle detaljer, skjermbilder og tekniske notater finner du i [Fullstendig kinesisk dokumentasjon](../../../README.md)

