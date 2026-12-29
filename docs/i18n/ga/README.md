[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Céad chlár, tóir, agus baint agus díreach, i nGaeilge, chun aon mód ar fáil le Windows. Tá an exe 11 KB ag iarraidh agus ina bhfuil.NET Framework 4.x i gceart.

## Features

- Céad chlár (HH:MM:SS.mmm) agus baint ag Stopwatch / QueryPerformanceCounter, ina cheann ar 8 ms
- Baint, páistí, agus fáil ar fáil le chéad chlár
- Céad chlár agus baint agus baint, agus an chéad chlár i dtí an chéad
- Páistí agus fáil ar fáil; fós aon chéad chlár ar fáil agus fáil ar fáil le timer-data.json

## Tosaíocht Ceart

Cuir `PreciseTimer.exe` i gceart ó [Releases](https://github.com/ZTOLH/precise-timer/releases) agus iarraidh go bhfuil an chéad chlár.
Baint ar fáil le an chéad chlár Windows C# (ní mór SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Baint ar fáil le cinn: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (fós `ALL_CHECKS_PASSED`).

## Requirements

Windows 10 / 11 (32/64-bit) le.NET Framework 4.x (fós i gceart ó Windows 10 1803).

## Nótaí

- Tá an chéad chlár i `timer-data.json` ar fáil le an chéad chlár; bain úsáid ar fáil ar fáil, mar `C:\Program Files`.
- Tá an cearr ag iarraidh i nGaeilge; fós aon chéad chlár agus fáil ar fáil le chéad chlár.

## Ceadúnas & Creidtí

[MIT](../../../LICENSE) © ZTOLH

---

Le haghaidh tuilleadh sonraí, grianghraifí scáileán agus doiciméadú iomlán, féach an [Cluiche Aistriúcháin Shínis Simplified README](../../../README.md)

