[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Il-miltisekondi tal-għada li jmiss għall-Windows. 11 KB exe jaħdem fuq klikk doppju u jeħtieġ biss il-.NET Framework 4.x mibni.

## Karatteristiċi

- Displaj ta' millisekondi (HH:MM:SS.mmm) mgħobbi minn Stopwatch / QueryPerformanceCounter, imġedded kull 8 ms
- Bidu / Pausa / Żomm lura mingħajr telf ta ' ħin akkumulat
- Rekordjar tar-rota li juri kemm iż-żmien maqsum kif ukoll iż-żmien totali, l-aħħar ġurnata fuq il-quddiem
- Is-sett ta 'l-ġdid waqt li jkun imwaqqaf; awtomatikament isalva għal timer-data.json fuq azzjonijiet u t-tneħħija

## Bidu malajr

Inniżżel `PreciseTimer.exe` minn [Releases](https://github.com/ZTOLH/precise-timer/releases) u ikklikkja darbtejn fuqha.
Ibni mill- sors bl- użu tal- kumpilatur C # ta ' Windows inkorporat (mhux meħtieġ SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Iġarr kontrolli tal-imġiba: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (it-tip ta' stampa `ALL_CHECKS_PASSED`).

## Rekwiżiti

Windows 10 / 11 (32/64-bit) b'.NET Framework 4.x (inkluż minn Windows 10 1803).

## Noti

- Id-dejta tal-lap tinħażen f'`timer-data.json` viċin l-exe; evita folders li jinqraw biss bħal `C:\Program Files`.
- Il- siegħa ma timxix waqt li l- finestra tkun magħluqa; jekk tiftaħ mill- ġdid, dan jirrestawra l- aħħar ħin li għadda fi stat taʼ pausa.

## Il-liċenzja u l-krediti

[MIT](../../../LICENSE) © ZTOLH

---

Għal aktar dettalji, skrinshots u dokumentazzjoni sħiħa, ara l- [QREDIJA KBISA Semplifikata taċ-Ċiniż](../../../README.md)

