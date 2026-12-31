[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Jednostavan fajl, prenosiv, milisekundni stoper za Windows.

## Karakteristike

- Milisekundni prikaz (HH:MM:SS.mmm) pokreće ga Stopwatch / QueryPerformanceCounter, osvežava se svakih 8 ms
- Start / Pause / Resume bez gubitka akumuliranog vremena
- Snimak kruga koji prikazuje i podeljeno vreme i ukupno vrijeme, najnovije krug na vrhu
- Reset dok je na pauzi; automatski sačuva u timer-data.json prilikom akcije i izlaza

## Brz početak

Preuzmi `PreciseTimer.exe` sa [Releases] ((https://github.com/ZTOLH/precise-timer/releases) i duplo klikni na njega.
Izradite iz izvora koristeći ugrađeni Windows C# kompajler (ne zahtijeva SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Provjeri ponašanje: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (izlazi `ALL_CHECKS_PASSED`).

## Zahtjevi

Windows 10 / 11 (32/64-bit) sa.NET Framework 4.x (uključen od Windows 10 1803).

## Uznake

- Podaci o krugu se čuvaju u `timer-data.json` pored exe-a; izbegavajte mape samo za čitanje kao što je `C:\Program Files`.
- Sat ne radi dok je prozor zatvoren; ponovno otvaranje vraća posljednje prošlo vrijeme u stanovištu pauze.

## Licencje i krediti

[MIT](../../../LICENSE) © ZTOLH

---

Za više detalja, snimaka ekrana i kompletnu dokumentaciju pogledajte [Cjelokupna pojednostavljena kineska README](../../../README.md)

