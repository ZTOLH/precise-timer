[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Tuairisceáil cruinn

Clock stopwatch milli-seacons ar leith, a bhfuil aon brath air le haghaidh Windows.

## Features

- Taispeántas míleacona (HH:MM:SS.mmm) a chumhachtú ag Stopwatch / QueryPerformanceCounter, athnuaite gach 8 ms
- Tosaigh / Pause / Athscríobh gan aon chaillteanas ama cumlaithe
- Taisc ar an gcuairte a thaispeánann an t-am roinnte agus an t-aistriú iomlán, an cuairt is déanaí ar bharr
- Athshocraigh agus tá sé ar pause; Saves auto to timer-data.json on actions and exit

## Tosaíocht Ceart

Íoslódáil `PreciseTimer.exe` ó [Releases](https://github.com/ZTOLH/precise-timer/releases) agus cliceáil dá phlé air.
Déan as an bhfoinse ag baint úsáide as an comhaighéir C# Windows suiteáilte (ní gá SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Déan seiceálacha iompar: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (prints `ALL_CHECKS_PASSED`).

## Requirements

Windows 10 / 11 (32/64-bit) le.NET Framework 4.x (a chuimsítear ó Windows 10 1803).

## Nótaí

- Tá sonraí lap stóráilte i `timer-data.json` in aice leis an exe; seachnóidh cóipí léitheoireachta amháin mar shampla `C:\Program Files`.
- Ní rith an clog nuair a bhíonn an fhuinneog dúnta; ath-osclaíonn sé an t-am tar éis dul thar lear i staid pausaithe.

## Ceadúnas & Creidtí

[MIT](../../../LICENSE) © ZTOLH

---

Le haghaidh tuilleadh sonraí, grianghraifí scáileán agus doiciméadú iomlán, féach an [Cluiche Aistriúcháin Shínis Simplified README](../../../README.md)

