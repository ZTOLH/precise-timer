[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

A single-file, portable, zero-dependency millisecond stopwatch rau Windows. The 11 KB exe khiav ntawm double-click thiab tsuas xav tau lub built-in.NET Framework 4.x.

## Cov yam ntxwv

- Millisecond qhia (HH: MM: SS.mmm) powered by Stopwatch / QueryPerformanceCounter, refreshed txhua 8 ms
- Start / Pause / Resume nrog tsis muaj kev poob ntawm cov sij hawm tau khaws cia
- Lub sij hawm sau ntawv qhia txog lub sijhawm sib faib thiab tag nrho lub sijhawm, tshiab tshaj plaws lub caij saum toj no
- Reset thaum lub sij hawm kaw; auto-saves rau timer-data.json txog kev ua thiab tawm

## Ntxiv mus

Download tau `PreciseTimer.exe` los ntawm [Tshaj tawm] (https://github.com/ZTOLH/precise-timer/releases) thiab double-click nws.
Build los ntawm cov ntaub ntawv siv lub built-in Windows C # compiler (tsis SDK yuav tsum tau):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Ua kom pom kev ua: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (prints `ALL_CHECKS_PASSED`).

## Cov kev xav tau

Windows 10 / 11 (32/64-bit) nrog.NET Framework 4.x (ntxiv txij li Windows 8).

## Nqe

- Lap ntaub ntawv yog khaws cia hauv `timer-data.json` tom qab lub exe; tsis txhob nyeem-nyob xwb folders xws li `C:\Program Files`.
- Lub sijhawm tsis khiav thaum lub qhov rai kaw; rov qhib dua yuav rov qab tau cov sij hawm dhau los hauv txoj kev tsaus ntuj.

## Daim ntawv tso cai & Credits

[MIT](../../../LICENSE) © ZTOLH

---

Rau ntau yam ntxiv, screenshots thiab tag nrho cov ntaub ntawv, saib [Full Simplified Chinese README](../../../README.md)

