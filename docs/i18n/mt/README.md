[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreċiżaTimer

Stopwatch ta' millisekondi b'fajl wieħed, portabbli u mingħajr dipendenza fuq xejn għal Windows. L-exe ta' 11 KB jaħdem bi klikk doppju u jeħtieġ biss.NET Framework 4.x mibni fih.

## Karatteristiċi

- Wiri ta' millisekondi (HH:MM:SS.mmm) imħaddem minn Stopwatch / QueryPerformanceCounter, aġġornat kull 8 ms
- Ibda / iwaqqaf / jerġa ' jibda mingħajr telf ta ' ħin akkumulat
- Ir-rekordjar tar-ristorant li juri kemm il-ħin maqsum kif ukoll il-ħin totali, l-aktar dawra reċenti fuq nett
- Reset waqt li tkun paused; awtomatikament jiffranka għal timer-data.json fuq azzjonijiet u ħruġ

## Bidu malajr

Niżżel `PreciseTimer.exe` minn [Releases](https://github.com/ZTOLH/precise-timer/releases) u ikklikkjaha darbtejn.
Ibni mis-sors billi tuża l-kompilatur Windows C# inkorporat (mhux meħtieġ SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Iċċekkjar tal-imġiba: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (tipprinta `ALL_CHECKS_PASSED`).

## Rekwiżiti

Windows 10 / 11 (32/64-bit) b'.NET Framework 4.x (inkluż minn Windows 10 1803).

## Noti

- Id-dejta tal-lap hija maħżuna f'`timer-data.json` ħdejn l-exe; jevitaw folders li jinqraw biss bħal `C:\Program Files`.
- L-arloġġ ma jiċċaqlaqx waqt li t-tieqa tkun magħluqa; meta tinfetaħ mill-ġdid, jerġa' jiġi stabbilit l-aħħar ħin li jkun għadda fi stat ta' waqfien.

## Il-liċenzja u l-krediti

[MIT](../../../LICENSE) © ZTOLH

---

Għal aktar dettalji, skrinshots u dokumentazzjoni sħiħa, ara l- [QREDIJA KBISA Semplifikata taċ-Ċiniż](../../../README.md)

