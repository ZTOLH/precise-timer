[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Precizni tajmer

Jednostavan, prenosiv, milisekundni kronometar za Windows.

## Označenja

- Prikaz milisekundi (HH:MM:SS.mmm) pokreće Stopwatch / QueryPerformanceCounter, osvežava se svakih 8 ms
- Nastavljanje bez gubitka vremena
- Snimak krugova koji prikazuje i razdvojeno vrijeme i ukupno vrijeme, najnovije krugove na vrhu
- Reset dok je na pauzi; automatski čuva u timer-data.json na akcije i izlaza

## Brz početak

Preuzmite `PreciseTimer.exe` iz [Releases] ((https://github.com/ZTOLH/precise-timer/releases) i dvaput kliknite na njega.
Izradite iz izvora koristeći ugrađeni Windows C # kompajler (ne zahtijeva SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Provjeriti ponašanje: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (izlazi `ALL_CHECKS_PASSED`).

## Zahtjevi

Windows 10 / 11 (32/64-bit) s.NET Frameworkom 4.x (uključen od Windows 10 1803).

## Unimka

- Podaci o krugu pohranjeni su u `timer-data.json` pored exe-a; izbjegavajte mape za samo čitanje kao što je `C:\Program Files`.
- Sat ne radi dok je prozor zatvoren; ponovno otvaranje vraća posljednje proteklo vrijeme u stanju pauze.

## Licencje i krediti

[MIT](../../../LICENSE) © ZTOLH

---

Za više detalja, snimaka zaslona i potpune dokumentacije pogledajte [Potpuni pojednostavljeni kineski README](../../../README.md)

