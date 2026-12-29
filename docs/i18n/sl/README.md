[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Enostaven, prenosni, brez odvisnosti milisekundni stopač za Windows. 11 KB izvedba se izvaja s dvojno klikom in potrebuje samo vgrajen.NET Framework 4.x.

## Značilnosti

- Prikaz v milisekundah (HH:MM:SS.mmm) z uporabo Stopwatch / QueryPerformanceCounter, posodabljen vsakih 8 ms
- Začni / prekliči / nadaljuj brez izgube skupnega časa
- Zabeleževanje časovnih razdalj, ki prikazujejo oboje razdalo in skupno časovno razdaljo, najnovejša zabeležena na vrhu
- Ponastavi pri preklicu; avtomatsko shranjuje v datoteki timer-data.json pri vseh akcijah in izhodu

## Hitro začetek

Prenesi `PreciseTimer.exe` iz [Izvajanja](https://github.com/ZTOLH/precise-timer/releases) in dvojno klikni na njega.
Zgradi iz viri s vgrajenim C# kompilatorjem za Windows (ni potrebna SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Izvedi preverjanje ponašanja: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (izpiše `ALL_CHECKS_PASSED`).

## Zahteve

Windows 10 / 11 (32/64-bit) z vgrajenim.NET Framework 4.x (vključen od Windows 10 1803).

## Opombe

- Podatki o časovnih razdaljah so shranjeni v `timer-data.json` ob izvedbi; izogibajte se čitljivim mapam kot je `C:\Program Files`.
- Urna ne deluje, ko je okno zaprto; ponovno odpravljanje vrneta preostanek časa v stanju preklicanega.

## Licenca in krediti

[MIT](../../../LICENSE) © ZTOLH

---

Za več podrobnosti, zaslone in celotno dokumentacijo glejte [Celotna preprosta kitajska README](../../../README.md)

