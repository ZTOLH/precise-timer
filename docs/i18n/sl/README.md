[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Enopostojna, prenosna, ničelno odvisna milisekundna stopova za Windows. 11 KB exe deluje z dvojnim klikom in potrebuje samo vgrajen.NET Framework 4.x.

## Značilnosti

- Milsekundni zaslon (HH:MM:SS.mmm) z napravo Stopwatch / QueryPerformanceCounter, ki se posodablja vsakih 8 ms
- Začetek / Pauza / nadaljevanje brez izgube časa
- Navedba krogov, ki prikazuje tako razdeljeno čas kot celotno čas, najnovejši krog na vrhu
- Ponovno nastavitev med prekinitvijo; samodejno shranjuje na timer-data.json pri delih in izhodu

## Hitro začetek

Izprite `PreciseTimer.exe` iz [Releases](https://github.com/ZTOLH/precise-timer/releases) in dvakrat kliknite na njega.
Izgradite iz vira z vgrajenim kompilirom Windows C# (ni potrebno SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Izvajanje preverjanja vedenja: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (iztisk `ALL_CHECKS_PASSED`).

## Zahteve

Windows 10 / 11 (32/64-bit) z.NET Frameworkom 4.x (vključen od Windows 10 1803).

## Opombe

- Podatki o potku so shranjeni v `timer-data.json` poleg exe; izognite se polnikom samo za branje, kot je `C:\Program Files`.
- Ura ne deluje, medtem ko je okno zaprt; ponovno odprtje obnovuje zadnji prehod čas v stanju ustavitve.

## Licenca in krediti

[MIT](../../../LICENSE) © ZTOLH

---

Za več podrobnosti, zaslone in celotno dokumentacijo glejte [Celotna preprosta kitajska README](../../../README.md)

