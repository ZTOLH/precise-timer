[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Jednostavan, prenosiv sat za zaustavljanje sa nulom zavisnošću za Windows. 11 KB exe se radi na dvostruko klikanje i samo je potreban ugrađen.NET Framework 4.x.

## Karakteristike

- Milisekundni ekran (HH:MM:SS.mmm) sa Stopwatch / QueryPerformanceCounter, osvežava se svakih 8 ms
- Početak / Pauza / Nastavljanje bez gubitka napunjenog vremena
- Prikaz krugova koji prikazuje i raspodjeljeno vreme i ukupno vrijeme, najnoviji krug na vrhu
- Nastavljanje dok je pauz; automatsko spašavanje na timer-data.json na akcijama i izlazu

## Brz početak

Priključite `PreciseTimer.exe` sa [Releases](https://github.com/ZTOLH/precise-timer/releases) i dvostruko kliknite na njega.
Izgradite iz izvora koristeći ugrađeni Windows C# kompijer (nije potrebno SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Izvodite provere ponašanja: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (izbriše `ALL_CHECKS_PASSED`).

## Zahtjevi

Windows 10 / 11 (32/64-bit) sa.NET Framework 4.x (uključen od Windows 10 1803).

## Uznake

- Datoteke za lap se čuvaju u `timer-data.json` pored exe-a; izbjegavajte datoteke samo za čitanje kao što je `C:\Program Files`.
- Sat ne radi dok je prozor zatvoren; ponovno otvaranje vraća poslednji prošao vreme u stanju pauze.

## Licencje i krediti

[MIT](../../../LICENSE) © ZTOLH

---

Za više detalja, snimaka ekrana i kompletnu dokumentaciju pogledajte [Cjelokupna pojednostavljena kineska README](../../../README.md)

