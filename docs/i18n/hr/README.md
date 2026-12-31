[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Prijenosna štoperica u milisekundama bez ovisnosti o jednoj datoteci za Windows. 11 KB exe pokreće se dvostrukim klikom i treba samo ugrađeni.NET Framework 4.x.

## Označenja

- Prikaz milisekundi (HH:MM:SS.mmm) pokreće Štoperica / QueryPerformanceCounter, osvježava se svakih 8 ms
- Pokretanje/pauziranje/nastavak bez gubitka akumuliranog vremena
- Snimanje kruga koje prikazuje međuvrijeme i ukupno vrijeme, najnoviji krug na vrhu
- Poništi tijekom pauze; automatsko spremanje u timer-data.json pri radnjama i izlazu

## Brz početak

Preuzmite `PreciseTimer.exe` s [Izdanja](https://github.com/ZTOLH/precise-timer/releases) i dvaput kliknite na njega.
Izgradite iz izvora koristeći ugrađeni Windows C# kompajler (nije potreban SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Pokrenite provjere ponašanja: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (ispisuje `ALL_CHECKS_PASSED`).

## Zahtjevi

Windows 10 / 11 (32/64-bitni) s.NET Framework 4.x (uključen od Windows 10 1803).

## Unimka

- Podaci o krugu pohranjeni su u `timer-data.json` pored exe; izbjegavajte mape samo za čitanje kao što je `C:\Program Files`.
- Sat ne radi dok je prozor zatvoren; ponovno otvaranje vraća zadnje proteklo vrijeme u stanju pauze.

## Licencje i krediti

[MIT](../../../LICENSE) © ZTOLH

---

Za više detalja, snimaka zaslona i potpune dokumentacije pogledajte [Potpuni pojednostavljeni kineski README](../../../README.md)

