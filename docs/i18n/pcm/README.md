[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer — Millisecond Stopwatch Wey Dey Exact

One single-file, portable, zero-dependency millisecond stopwatch for Windows. Di 11 KB exe just dey run when you double-click am, and e only need di .NET Framework 4.x wey Windows already get.

## Di Main Thing Dem

- E dey show millisecond (HH:MM:SS.mmm) with Stopwatch / QueryPerformanceCounter, e dey refresh every 8 ms
- Start / Pause / Resume — when you pause, di time wey don collect no go lost
- Lap record dey show both split time and total time, di newest lap dey top
- You fit reset while e dey paused; e dey auto-save to timer-data.json whenever you do something and when you close am

## How to Start Am Quick

Download `PreciseTimer.exe` from [Releases](https://github.com/ZTOLH/precise-timer/releases) and double-click am.
Build am from source with di C# compiler wey Windows already get (you no need SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Check how e dey behave: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (e go print `ALL_CHECKS_PASSED`).

## Wetin You Need

Windows 10 / 11 (32/64-bit) with .NET Framework 4.x (e dey come inside Windows from 10 1803).

## Take Note

- Lap data dey stay inside `timer-data.json` right beside di exe; no put am for read-only folder like `C:\Program Files`.
- Di clock no dey count when you close di window; when you open am again, e go bring back di last elapsed time paused.

---

For all di details, screenshots and technical notes, check [Full Chinese Doc](../../../README.md)

