[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Wan single-file, portable, zero-dependency millisecond stopwatch for Windows. The 11 KB exe runs on double-click and only needs the built-in.NET Framework 4.x.

## Feature

- Display of milliseconds (HH:MM:SS.mmm) powered by Stopwatch / QueryPerformanceCounter, refreshed every 8 ms
- Start / Pause / Resume without loss of accumulated time
- Recording long lap i shown both split time and total time, newest lap on top
- Reset taem i paused; auto-saves to timer-data.json on actions and exit

## Start

Fasem `PreciseTimer.exe` from [Releases](https://github.com/ZTOLH/precise-timer/releases) and double-click it.
Build from source using the built-in Windows C# compiler (no SDK required):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Run behavior checks: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (prints `ALL_CHECKS_PASSED`).

## Requirements

Windows 10/11 (32/64-bit) with.NET Framework 4.x (included since Windows 8.1).

## Not blong

- Data blong lap i save long `timer-data.json`, mo i no save long read-only folders olsem `C:\Program Files`.
- The clock does not run while the window is closed; reopening restores the last elapsed time in paused state.

## Lisensi mo Credits

[MIT](../../../LICENSE) © ZTOLH

---

For more details, screenshots and full documentation, see the [Full Simplified Chinese README](../../../README.md)

