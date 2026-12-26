[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Isang file, portable na millisecond stopwatch na walang dependencies para sa Windows. Ang 11 KB exe ay bubuksan sa dobleng click at nangangailangan lamang ng built-in na .NET Framework 4.x.

## Mga Pangunahing Tampok

- Millisecond display (HH:MM:SS.mmm) gamit ang Stopwatch / QueryPerformanceCounter, nagre-refresh bawat 8 ms
- Simulan / I-pause / Ipagpatuloy nang hindi nawawala ang naipong oras
- Pag-record ng lap na may split time at total time, pinakabagong lap sa itaas
- I-reset habang naka-pause; awtomatikong nagse-save sa timer-data.json sa mga aksyon at pagsara

## Mabilis na Pagsisimula

I-download ang `PreciseTimer.exe` mula sa [Releases](https://github.com/ZTOLH/precise-timer/releases) at i-double click.
I-build mula sa source gamit ang built-in C# compiler ng Windows (hindi kailangan ang SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Patakbuhin ang behavioral checks: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (nagpi-print ng `ALL_CHECKS_PASSED`).

## Mga Kinakailangan sa System

Windows 10 / 11 (32/64-bit) na may .NET Framework 4.x (kasama simula Windows 10 1803).

## Mga Tala

- Ang data ng lap ay naka-save sa `timer-data.json` katabi ng exe; iwasan ang read-only na folder gaya ng `C:\Program Files`.
- Hindi tumatakbo ang orasan habang sarado ang window; kapag muling binuksan, naibabalik ang huling oras sa paused state.

## Lisensya at Kredito

[MIT](../../../LICENSE) © ZTOLH

---

Para sa buong detalye, screenshot at teknikal na tala, tingnan ang [Buong dokumentasyong Tsino](../../../README.md)

