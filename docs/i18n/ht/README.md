[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Yon sèl-file, pòtab, nul depandans milisegonn stopwatch pou Windows. 11 KB exe a kouri sou double klike epi sèlman bezwen an te bati nan.NET Framework 4.x.

## Karakteristik

- Ekran milisekond (HH:MM:SS.mmm) ki gen pouvwa pa Stopwatch / QueryPerformanceCounter, refresh chak 8 ms
- Kòmanse / Paze / Resiye san pèdi tan akimile
- Enskripsyon nan wonn montre tou de tan divize ak total tan, dènye vire sou tèt la
- Retounen pandan y ap paze; otomatikman sove nan timer-data.json sou aksyon ak sòti

## Kòmanse rapid

Download `PreciseTimer.exe` nan [Releases](https://github.com/ZTOLH/precise-timer/releases) epi double klike sou li.
Bati soti nan sous lè l sèvi avèk bati-an Windows C # konpiyeur (pa gen okenn SDK mande):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Fè tcheke konpòtman: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (prent `ALL_CHECKS_PASSED`).

## Rechèch

Windows 10 / 11 (32/64-bit) ak.NET Framework 4.x (enkli depi Windows 10 1803).

## Nòt

- Done lap estoke nan `timer-data.json` akote exe a; evite katab li-sèlman tankou `C:\Program Files`.
- Wòch la pa kouri pandan fenèt la fèmen; relouvri retounen dènye tan ki pase nan eta a sispann.

## Lisans & Kredi

[MIT](../../../LICENSE) © ZTOLH

---

Pou plis detay, ekran ak dokiman konplè, gade [README Chinwa Senplifye konplè](../../../README.md)

