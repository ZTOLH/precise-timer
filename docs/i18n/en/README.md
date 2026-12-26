[简体中文](../../../README.md) · **English** · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

A single-file, portable, zero-dependency millisecond stopwatch for Windows. The 11 KB exe runs on double-click and only needs the built-in .NET Framework 4.x.

## Key Features

- Millisecond display (HH:MM:SS.mmm) powered by Stopwatch / QueryPerformanceCounter, refreshed every 8 ms
- Start / Pause / Resume with no loss of accumulated time
- Lap recording showing both split time and total time, newest lap on top
- Reset while paused; auto-saves to timer-data.json on actions and exit

## Quick Start

Download `PreciseTimer.exe` from [Releases](https://github.com/ZTOLH/precise-timer/releases) and double-click it.
Build from source using the built-in Windows C# compiler (no SDK required):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Run behavioral checks: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (prints `ALL_CHECKS_PASSED`).

## Requirements

Windows 10 / 11 (32/64-bit) with .NET Framework 4.x (included since Windows 10 1803).

## Notes

- Lap data is stored in `timer-data.json` next to the exe; avoid read-only folders such as `C:\Program Files`.
- The clock does not run while the window is closed; reopening restores the last elapsed time in paused state.

## License & Credits

[MIT](../../../LICENSE) © ZTOLH

---

For full details, screenshots and technical notes, see [Full Chinese documentation](../../../README.md)
