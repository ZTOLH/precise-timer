[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

A 11 KB exe e go na a duplakliki èn a abi fanowdu fu de nanga a bun-ati.NET Framework 4.x.

## Feiti

- Milisekondi-display (HH:MM:SS.mmm) fu Stopwatch / QueryPerformanceCounter, e kenki sani baka ibri 8 ms
- Start / Pause / Resume without loss of accumulated time
- Lap-recording e sori a splitti ten nanga a totali ten, na moro kaba
- Resi fu di a de na pasi; e arki automatic-saves to timer-data.json on actions and exit

## Start

Meki `PreciseTimer.exe` kon na ini [Releases](https://github.com/ZTOLH/precise-timer/releases) èn meki wan dopu-kliki.
Konstrui fu a bron-tekst nanga a Windows C# kompiler (no SDK de fanowdu):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Run behavior checks: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (prints `ALL_CHECKS_PASSED`).

## Reki

Windows 10 / 11 (32/64-bit) nanga.NET Framework 4.x (inklui te go miti Windows 2018).

## Noti

- A de wan fu den fosi wik `timer-data.json` i-editor di e gi a skript na ini HTML, ma no na so leki a Wi `C:\Program Files` kipedia.
- A kloku no e go te a wini ben tapu. Te yu e meki en baka, dan a e tyari den fosi ten kon na ini di a ben tapu tu.

## Lisensi & Credits

[MIT](../../../LICENSE) © ZTOLH

---

Fu moro deki-ati, screenshots nanga furu tra sani, luku a wiki fu [Futu Simplified Chinese README](../../../README.md)

