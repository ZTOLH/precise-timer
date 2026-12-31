[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Prenosna milisekundna kronometra z eno datoteko za Windows. 11 KB exe deluje s dvojnim klikom in potrebuje le vgrajeno.NET Framework 4.x.

## Značilnosti

- Milisekundni prikaz (HH:MM:SS.mmm) z Stopwatch / QueryPerformanceCounter, osvežen vsakih 8 ms
- Začetek / prekinitev / nadaljevanje brez izgube nakopičenega časa
- Posnetek krogov, ki prikazuje čas razcepljenja in skupni čas, najnovejši krog na vrhu
- Reset med pauziranjem; samodejno shrani v timer-data.json na dejanja in izhod

## Hitro začetek

Prenesite `PreciseTimer.exe` iz [Releases] ((https://github.com/ZTOLH/precise-timer/releases) in dvakrat kliknite.
Zgradite iz vira z vgrajenim Windowsovim C# prevajalnikom (ni potreben SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Izvajanje preverjanja vedenja: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (izdaja `ALL_CHECKS_PASSED`).

## Zahteve

Windows 10 / 11 (32/64-bitni) z.NET Framework 4.x (vključen od Windows 10 1803).

## Opombe

- Podatki o krogu so shranjeni v `timer-data.json` poleg exe; izogibajte se mape samo za branje, kot je `C:\Program Files`.
- Ura ne teče, ko je okno zaprto; ponovno odprtje obnovi zadnji pretekli čas v stanju pauze.

## Licenca in krediti

[MIT] ((LICENSE) © ZTOLH

---

Za več podrobnosti, zaslone in celotno dokumentacijo glejte [Celotna preprosta kitajska README](../../../README.md)

