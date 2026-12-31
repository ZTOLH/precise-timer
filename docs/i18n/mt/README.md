[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Stopwatch millisekonda ta' fajl wieħed, portabbli, ta' dipendenza żero għall-Windows. L-exe 11 KB jaħdem fuq double-click u jeħtieġ biss il-mibnija.NET Framework 4.x.

## Karatteristiċi

- Display millisekonda (HH:MM:SS.mmm) imħaddem minn Stopwatch / QueryPerformanceCounter, aggornat kull 8 ms
- Ibda / Pawża / Ibda mingħajr telf ta 'ħin akkumulat
- Reġistrazzjoni tal-ħoġor li turi kemm il-ħin maqsum kif ukoll il-ħin totali, l-aktar ħoġor ġodda fuq nett
- Irrisettja waqt waqfa qasira; iffrankar awtomatiku għal timer-data.json fuq azzjonijiet u ħruġ

## Bidu malajr

Niżżel `PreciseTimer.exe` minn [Releases](https://github.com/ZTOLH/precise-timer/releases) u ikklikkja darbtejn fuqu.
Ibni mis-sors billi tuża l-kompilatur C# tal-Windows (l-ebda SDK meħtieġ):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Mexxi kontrolli tal-imġieba: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (jistampa `ALL_CHECKS_PASSED`).

## Rekwiżiti

Windows 10 / 11 (32/64-bit) b'.NET Framework 4.x (inkluż mill-Windows 10 1803).

## Noti

- Id-dejta tal-ħoġor hija maħżuna f'`timer-data.json` ħdejn l-exe; evita folders li jinqraw biss bħal `C:\Program Files`.
- L-arloġġ ma jaħdimx waqt li t-tieqa tkun magħluqa; il-ftuħ mill-ġdid jerġa' jġib l-aħħar ħin li għadda fi stat ta' waqfa.

## Il-liċenzja u l-krediti

[MIT](../../../LICENSE) © ZTOLH

---

Għal aktar dettalji, skrinshots u dokumentazzjoni sħiħa, ara l- [QREDIJA KBISA Semplifikata taċ-Ċiniż](../../../README.md)

