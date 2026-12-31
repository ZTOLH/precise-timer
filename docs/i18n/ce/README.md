[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

A single-file, portable, zero-dependency millisecond stopwatch for Windows.The 11 KB exe runs on double-click and only needs the built-in.NET Framework 4.x.

## Функции

- Display milisegundo (HH:MM:SS.mmm) powered by Stopwatch / QueryPerformanceCounter, refreshed every 8 ms
- Start / Pause / Resume bez izguby akumulovaného času
- Lap recording showing both split time and total time, newest lap on top - 1080p HD video
- Reset while paused; auto-saves to timer-data.json on actions and exit

## Quick Start

Deskarga `PreciseTimer.exe` de [Releases] (https://github.com/ZTOLH/precise-timer/releases) y doble-clicka.
Build from source using the built-in Windows C# compiler (no SDK required):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Run behavioral checks: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (prints `ALL_CHECKS_PASSED`).

## Рекомендации

Windows 10 / 11 (32/64-bit) with.NET Framework 4.x (inclused since Windows 8).

## Ноты

- Lap data is stored in `timer-data.json` next to the exe; avoid read-only folders such as `C:\Program Files`.
- Клочок не работает пока окно закрыто; при повторном открытии восстанавливается последний прошедший время в паузированном состоянии.

## Licence & Credits

[MIT](../../../LICENSE) © ZTOLH

---

For more details, screenshots and full documentation, see the Detailed description of this page. [Simplified Chinese README](../../../README.md)

