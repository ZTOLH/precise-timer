[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Ko e 11 KB exe fakaʻaongaʻi ki he kaunga-tupu pea lava ia ke nau faka'aonga'i 'a e built-in.NET Framework 4.x.

## Faka'aonga'i

- ʻOku fakaʻaongaʻi e ngaahi meʻa 'oku faka'ata ki he HH:MM:SS.mmm, kuo fokotuʻu mei Stopwatch / QueryPerformanceCounter, ko hono siofi ia kotoa pē
- Fakahangatonu / Pau / Siasi mo ha mate 'o e taimi kuo to'o
- Lap recording showing both split time and total time, newest lap on top
- Faka'aonga'i 'o e taimi kuo pau; faka'aongaʻi-tau ki he timer-data.json mei he ngaahi ngāue mo e ʻalu

## Fakahingoa ʻo e Faʻahinga

Fakasiaki `PreciseTimer.exe` mei he [Releases] (https://github.com/ZTOLH/precise-timer/releases) pea kikite-double ia.
Build mei he ngaahi me'a fakangatangata ʻo e Windows C # compiler (no SDK required):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Run ngaahi fakamatala ki he ngaue: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (prints `ALL_CHECKS_PASSED`).

## Requirements

Windows 10 / 11 (32/64-bit) mo e.NET Framework 4.x (fakamavahe mei he Windows 98).

## Fakahinohino

- Ko e fakamatala Lap kuo mavahe mei he `timer-data.json` ki ai ko e exe; fakakau atu ki he ngaahi folders 'o hange ko e `C:\Program Files`.
- ʻOku ne fakaʻaongaʻi e ngaahi me'a kuo pau ke fai ki he taimi ko ia.

## Laiseni mo e ngaahi totongi

[MIT](../../../LICENSE) © ZTOLH

---

ʻI he ngaahi fakamatala lahi ange, screenshots mo e ngaahi tohi ngāue kotoa pē, vakai ki [Full Simplified Chinese README](../../../README.md)

