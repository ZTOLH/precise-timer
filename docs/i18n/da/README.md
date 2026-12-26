[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

En enkeltfil, bærbar millisekund-stopur uden afhængigheder til Windows. Den 11 KB store exe startes med dobbeltklik og kræver kun den indbyggede .NET Framework 4.x.

## Hovedfunktioner

- Millisekundvisning (HH:MM:SS.mmm) drevet af Stopwatch / QueryPerformanceCounter, opdateres hvert 8. ms
- Start / Pause / Fortsæt uden tab af akkumuleret tid
- Omgangsregistrering med både deltid og totaltid, nyeste omgang øverst
- Nulstil under pause; automatisk gem til timer-data.json ved handlinger og lukning

## Hurtig start

Download `PreciseTimer.exe` fra [Releases](https://github.com/ZTOLH/precise-timer/releases) og dobbeltklik.
Byg fra kildekoden med Windows' indbyggede C#-compiler (ingen SDK nødvendig):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Kør adfærdskontroller: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (udskriver `ALL_CHECKS_PASSED`).

## Systemkrav

Windows 10 / 11 (32/64-bit) med .NET Framework 4.x (indbygget siden Windows 10 1803).

## Noter

- Omgangsdata gemmes i `timer-data.json` ved siden af exe; undgå skrivebeskyttede mapper som `C:\Program Files`.
- Uret kører ikke, mens vinduet er lukket; ved genåbning gendannes seneste forløbne tid i pauset tilstand.

## Licens og kreditering

[MIT](../../../LICENSE) © ZTOLH

---

Alle detaljer, skærmbilleder og tekniske noter finder du i [Fuld kinesisk dokumentation](../../../README.md)

