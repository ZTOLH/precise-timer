[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Jedinica datoteka, portabilna, bez ovisnosti o bibliotekama za mjerenje milisekundi za Windows. Izvršni program od 11 KB pokreće se na dvostruki klik i samo zahtijeva ugrađeni.NET Framework 4.x.

## Karakteristike

- Prikaz u milisekundama (HH:MM:SS.mmm) osnovan na Stopwatch / QueryPerformanceCounter, ažuriran svakih 8 ms
- Pokretanje / pauza / nastavak bez gubitka akumulirane vremenske vrijednosti
- Snimanje pojedinačnih vremenskih intervala koji prikazuje i vrijeme razmaka, i ukupno vrijeme, najnoviji interval na vrhu
- Poništavanje dok je pauziran; automatsko sačuvanje u datoteku timer-data.json pri svakom djelovanju i izlasku

## Brz početak

Preuzmite `PreciseTimer.exe` s [Ispuštanja](https://github.com/ZTOLH/precise-timer/releases) i dvostruki klik na njega.
Izradite iz izvornog koda koristeći ugrađen kompajler C# za Windows (bez potrebe za SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Pokrenite provjere ponašanja: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (ispisuje `ALL_CHECKS_PASSED`).

## Zahtjevi

Windows 10 / 11 (32/64-bit) s.NET Framework 4.x (uključen od Windows 10 1803).

## Uznake

- Podaci o pojedinačnim vremenskim intervalima se čuvaju u `timer-data.json` pored izvršnog programa; izbjegavajte čitane mapes kao što je `C:\Program Files`.
- Sat ne radi dok je prozor zatvoren; ponovno otvaranje vodi do vraćanja prethodno izračunatog vremenskog intervala u stanju pauze.

## Licencje i krediti

[MIT](../../../LICENSE) © ZTOLH

---

Za više detalja, snimaka ekrana i kompletnu dokumentaciju pogledajte [Cjelokupna pojednostavljena kineska README](../../../README.md)

