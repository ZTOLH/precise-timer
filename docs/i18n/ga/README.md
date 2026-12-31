[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Stopwatch aon-fhicíle, iniompartha, gan aon spleáchas millisecond do Windows. Ritheann an exe 11 KB ar dhúbailte-cliceáil agus ní gá ach.NET Framework 4.x tógtha isteach.

## Features

- Taispeántas milliseicéid (HH:MM:SS.mmm) faoi chumhacht Stopwatch / QueryPerformanceCounter, athnuaite gach 8 ms
- Tosaigh / Pause / Athghiniúint gan aon chaillteanas ama carntha
- Taifeadadh an chiorcal a léiríonn am scoilte agus am iomlán, an ciorcal is déanaí ar bharr
- Athshuiteáil agus é ar scor; sábhálann sé go huathoibríoch chuig timer-data.json ar ghníomhartha agus ar imeacht

## Tosaíocht Ceart

Íoslódáil `PreciseTimer.exe` ó [Releases] ((https://github.com/ZTOLH/precise-timer/releases) agus cliceáil dúbailte air.
Tógáil ó fhoinse ag baint úsáide as an comhlánaitheoir C# Windows ionsuite (ní gá SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Seol seiceálacha iompraíochta: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (printaíonn `ALL_CHECKS_PASSED`).

## Requirements

Windows 10 / 11 (32/64-bit) le.NET Framework 4.x (lena n-áirítear ó Windows 10 1803).

## Nótaí

- Stóráiltear sonraí lap i `timer-data.json` in aice leis an exe; seachain fillteáin léitheoireachta amháin mar `C:\Program Files`.
- Ní oibríonn an clog nuair a bhíonn an fhuinneog dúnta; athoscailt ag filleadh ar an am caite deireanach i riocht sos.

## Ceadúnas & Creidtí

[MIT](../../../LICENSE) © ZTOLH

---

Le haghaidh tuilleadh sonraí, grianghraifí scáileán agus doiciméadú iomlán, féach an [Cluiche Aistriúcháin Shínis Simplified README](../../../README.md)

