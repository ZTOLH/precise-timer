[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

In ien-bestân, draachbere, nul-ôfhinklikens millisekonde stopwatch foar Windows. De exe fan 11 KB rint op dûbelklik en hat allinich it ynboude.NET Framework 4.x nedich.

## Funksjes

- Millisekonde werjefte (HH:MM:SS.mmm) oandreaun troch Stopwatch / QueryPerformanceCounter, elke 8 ms ferfarske
- Start / Pause / Ferfetsje sûnder ferlies fan opboude tiid
- Lap-opname dy't sawol splittiid as totale tiid toant, nijste ronde boppe
- Reset wylst pauze; auto-saves nei timer-data.json op aksjes en útgong

## Snelstart

Download `PreciseTimer.exe` fan [Releases] (https://github.com/ZTOLH/precise-timer/releases) en dûbelklik derop.
Bou fan boarne mei de ynboude Windows C #-kompiler (gjin SDK fereaske):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Run gedrachskontrôles: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (printsje `ALL_CHECKS_PASSED`).

## Fersiken

Windows 10 / 11 (32/64-bit) mei.NET Framework 4.x (ynklusyf sûnt Windows 10 1803).

## Notysje

- Lap gegevens wurdt opslein yn `timer-data.json` neist de exe; foarkomme allinich-lêsmappen lykas `C:\Program Files`.
- De klok rint net wylst it rút ticht is; weriepening herstelt de lêste ferlyn tiid yn pauze steat.

## Lisinsje en tankbewiis

[MIT](../../../LICENSE) © ZTOLH

---

Foar mear details, skermfoljekopyen en folsleine dokumintaasje sjoch de [Folslein ienfâldich Sjineesk READMEName](../../../README.md)

