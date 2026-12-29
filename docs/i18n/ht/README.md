[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Mèt kote, portabil, sans depans, pou mètre sekon pou Windows. Exe 11 KB te fèt run nan double-click ak lè tout.NET Framework 4.x te genyen.

## Karakteristik

- Mèt sekon (HH:MM:SS.mmm) pèmèt par Stopwatch / QueryPerformanceCounter, refreshe tout 8 ms
- Dwe mache, mache, re-ouvre pa pèmèt pèmèt mèt ak lè kote
- Mèt lap te genyen mèt kote ak mèt total, mèt nouvo te genyen nan tèt
- Rezete nan mache; save otomatik nan timer-data.json nan ak fè ak kote

## Kòmanse rapid

Tèl `PreciseTimer.exe` nan [Releases](https://github.com/ZTOLH/precise-timer/releases) ak double-click yo.
Konsa fè nan fèt ak kompilatòr C# pou Windows (pas SDK nesesè):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Fè kontre ak comportman: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (pou genyen `ALL_CHECKS_PASSED`).

## Rechèch

Windows 10 / 11 (32/64-bit) ak.NET Framework 4.x (yen genyen depi Windows 10 1803).

## Nòt

- Mèt lap te genyen nan `timer-data.json` kote exe; evite fòl genyen pou lè se `C:\Program Files`.
- Klock pa te fè nan lè fenèt kote; reouvre genyen mèt elapè kote nan etat mache.

## Lisans & Kredi

[MIT](../../../LICENSE) © ZTOLH

---

Pou plis detay, ekran ak dokiman konplè, gade [README Chinwa Senplifye konplè](../../../README.md)

