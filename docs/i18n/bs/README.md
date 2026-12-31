[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Prenosiva štoperica sa jednom datotekom i milisekundama bez zavisnosti za Windows. 11 KB exe se pokreće dvostrukim klikom i treba mu samo ugrađeni.NET Framework 4.x.

## Karakteristike

- Prikaz milisekundi (HH:MM:SS.mmm) koji pokreće Štoperica / QueryPerformanceCounter, osvježava se svakih 8 ms
- Start / Pauza / Nastavak bez gubitka akumuliranog vremena
- Snimak kruga koji prikazuje i udjelno vrijeme i ukupno vrijeme, najnoviji krug na vrhu
- Resetuj dok je pauziran; automatski se čuva u timer-data.json pri akcijama i izlazu

## Brz početak

Preuzmite `PreciseTimer.exe` sa [Releases](https://github.com/ZTOLH/precise-timer/releases) i dvaput kliknite na njega.
Napravi iz izvora koristeći ugrađeni Windows C# kompajler (nije potreban SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Pokrenite provjere ponašanja: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (ispisuje `ALL_CHECKS_PASSED`).

## Zahtjevi

Windows 10 / 11 (32/64-bit) sa.NET Framework 4.x (uključen od Windows 10 1803).

## Uznake

- Podaci o krugu su pohranjeni u `timer-data.json` pored exe; izbjegavajte fascikle samo za čitanje kao što je `C:\Program Files`.
- Sat ne radi dok je prozor zatvoren; ponovno otvaranje vraća posljednje proteklo vrijeme u pauziranom stanju.

## Licencje i krediti

[MIT](../../../LICENSE) © ZTOLH

---

Za više detalja, snimaka ekrana i kompletnu dokumentaciju pogledajte [Cjelokupna pojednostavljena kineska README](../../../README.md)

