[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Jednostavan, prenosiv sat za zaustavljanje s nulto-zavisnosti milicekundom za Windows. 11 KB exe radi na dvostrukom klikom i samo je potreban ugrađen.NET Framework 4.x.

## Označenja

- Milsekundni prikaz (HH:MM:SS.mmm) na snazi Stopwatch / QueryPerformanceCounter, osvežava se svakih 8 ms
- Početak / Pauza / Nastavljanje bez gubitka napunjenog vremena
- Prikaz krugova koji prikazuje i raspodjeljeno vrijeme i ukupno vrijeme, najnoviji krug na vrhu
- Nastavljanje dok je pauziran; automatsko spašavanje na timer-data.json u akcijama i izlazu

## Brz početak

Snimite `PreciseTimer.exe` iz [Releases](https://github.com/ZTOLH/precise-timer/releases) i dvostruko kliknite na njega.
Izgradite iz izvora pomoću ugrađenog Windows C# kompilera (nije potrebno SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Izvršite provjere ponašanja: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (izričnik `ALL_CHECKS_PASSED`).

## Zahtjevi

Windows 10 / 11 (32/64-bit) s.NET Framework 4.x (uključen od Windows 10 1803).

## Unimka

- Podaci o lap-u se čuvaju u `timer-data.json` uz exe; izbjegavajte složke samo za čitanje kao što je `C:\Program Files`.
- Sat ne radi dok je prozor zatvoren; ponovno otvaranje vraća posljednji prošao vrijeme u stanju pauze.

## Licencje i krediti

-Zapravo, to je bilo dobro.

---

Za više detalja, snimaka zaslona i potpune dokumentacije pogledajte [Potpuni pojednostavljeni kineski README](../../../README.md)

