[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Jedno-datotekovni, portabilan, bez ovisnosti o bibliotekama milisekundni sat za Windows. Izvršni program od 11 KB pokreće se s dvostrikom i zahtijeva samo ugrađeni.NET Framework 4.x.

## Označenja

- Prikaz u milisekundama (HH:MM:SS.mmm) osnovan na Stopwatch / QueryPerformanceCounter, ažurirano svakih 8 ms
- Pokretanje / pauiranje / nastavak bez gubitka akumulirane vremenske vrijednosti
- Snimljenje pojedinačnih vremenskih intervala koji prikazuje i vrijeme razmaka, i ukupno vrijeme, najnoviji interval na vrhu
- Poništavanje dok je sat pauiran; automatsko spremanje u datoteku timer-data.json pri izvršenju akcija i pri izlasku

## Brz početak

Preuzmite `PreciseTimer.exe` s [Ispuštanja](https://github.com/ZTOLH/precise-timer/releases) i dvostruki klik na njega.
Izradite iz izvora koristeći ugrađeni C# kompajler za Windows (bez potrebe za SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Pokrenite provjere ponašanja: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (ispisuje `ALL_CHECKS_PASSED`).

## Zahtjevi

Windows 10 / 11 (32/64-bit) s.NET Framework 4.x (uključen od Windows 10 1803).

## Unimka

- Podaci o pojedinačnim vremenskim intervalima se čuvaju u `timer-data.json` pored izvršnog programa; izbjegavajte složene mape koje imaju opciju samo za čitanje, poput `C:\Program Files`.
- Sat ne radi kada je prozor zatvoren; ponovno otvaranje vodi do vraćanja prethodno izvršenog vremena u stanju pauiranja.

## Licencje i krediti

[MIT](../../../LICENSE) © ZTOLH

---

Za više detalja, snimaka zaslona i potpune dokumentacije pogledajte [Potpuni pojednostavljeni kineski README](../../../README.md)

