[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Un timer ar dwez, portabil, zero-dependency pout mili-sekond ar Windows. L'exe 11 KB run e c'hoaz e bzhel l'echad.NET Framework 4.x.

## Perzhioù

- Ecran mili-sekond (HH:MM:SS.mmm) basad sur Stopwatch / QueryPerformanceCounter, renozit a 8 ms
- Deuzaez / Paus / Rezouez, sans pordi e temps akumulad
- Kervel ar dwez e c'hoaz e temps e temps total, e kervel e plus ezer ezer
- Rezoz e pausad; e s'arreto e z'arreto e timer-data.json e gwerzh e action e e exit

## Loc' hañ buan

Kevet `PreciseTimer.exe` e [Releases](https://github.com/ZTOLH/precise-timer/releases) e deuzaez e.
Kevet e bzhel e Windows C# compiler (z'echad SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Run e kontre e comportement: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (z'arreto `ALL_CHECKS_PASSED`).

## Reoù ret

Windows 10 / 11 (32/64-bit) a.NET Framework 4.x (e c'hoaz e 1803).

## Notenn

- E kervel ar dwez e z'arreto e `timer-data.json` e bzhel l'exe; e z'arreto e dwez e `C:\Program Files`.
- L'horloge ne run e c'hoaz e fenetre e z'arreto e temps e plus ezer ezer.

## Aotre & titouroù

[MIT](../../../LICENSE) © ZTOLH

---

Evit muioc'h a munudoù, skramm-lastez ha teuliadur leun, gwelit ar [README Sinaek eeunaet](../../../README.md)

