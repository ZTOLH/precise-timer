[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Stopuaireadóir aon-chomhad, iniompartha, milleasoicindí le haghaidh Windows. Ritheann an exe 11 KB ar dúbailte-cliceáil agus is gá ach an ionsuite i. NET Framework 4.x.

## Features

- Taispeántas millisecond (HH:MM:SS.mmm) faoi thiomáint ag Stopwatch / QueryPerformanceCounter, arna athnuachan gach 8 ms
- Tosaigh / Sos / Atosaigh gan aon chailliúint ama carntha
- Taifeadadh glúine a thaispeánann an t-am scoilte agus an t-am iomlán, an lap is nuaí ar an mbarr
- Athshocraigh agus é ar sos; sábhálann uathoibríoch chuig timer-data.json ar ghníomhartha agus scoir

## Tosaíocht Ceart

Íoslódáil `PreciseTimer.exe` ó [Eisiúintí] (https://github.com/ZTOLH/precise-timer/releases) agus cliceáil faoi dhó air.
Tóg ón bhfoinse ag baint úsáide as tiomsaitheoir Windows C# ionsuite (níl SDK ag teastáil):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Rith seiceálacha iompraíochta: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (priontaí `ALL_CHECKS_PASSED`).

## Requirements

Windows 10 / 11 (32/64-bit) le.NET Framework 4.x (san áireamh ó Windows 10 1803).

## Nótaí

- Stóráiltear sonraí glúine i `timer-data.json` in aice leis an exe; seachain fillteáin inléite amháin ar nós `C:\Program Files`.
- Ní ritheann an clog agus an fhuinneog dúnta; athosclaítear an t-am deireanach atá caite i staid shosaithe.

## Ceadúnas & Creidtí

[MIT](../../../LICENSE) © ZTOLH

---

Le haghaidh tuilleadh sonraí, grianghraifí scáileán agus doiciméadú iomlán, féach an [Cluiche Aistriúcháin Shínis Simplified README](../../../README.md)

