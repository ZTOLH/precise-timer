[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Ühe failiga kaasaskantav, nullsõltuvusega millisekundite stopper Windowsi jaoks. 11 KB exe töötab topeltklõpsuga ja vajab ainult sisseehitatud.NET Framework 4.x.

## Eesmärgid

- Millisekundite ekraan (HH:MM:SS.mmm), mida toidab stopper / QueryPerformanceCounter, värskendatakse iga 8 ms järel
- Käivitage / peatage / jätkake kogunenud aega kaotamata
- Ringisalvestus, mis näitab nii vaheaega kui ka koguaega, uusim ring peal
- Lähtesta peatatud ajal; salvestab toimingute ja väljumise korral automaatselt faili timer-data.json

## Kiire algus

Laadige `PreciseTimer.exe` alla jaotisest [Releases] (https://github.com/ZTOLH/precise-timer/releases) ja topeltklõpsake seda.
Ehitage allikast, kasutades sisseehitatud Windowsi C# kompilaatorit (SDK-d pole vaja):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Käivitage käitumiskontrollid: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (prindib `ALL_CHECKS_PASSED`).

## Nõuded

Windows 10/11 (32/64-bitine) koos.NET Framework 4.x-ga (kaasas alates Windows 10 1803).

## Märkused

- Ringiandmed salvestatakse `timer-data.json`-sse exe kõrval; vältige kirjutuskaitstud kaustu, nagu `C:\Program Files`.
- Kell ei tööta, kui aken on suletud; taasavamine taastab viimase kulunud aja peatatud olekus.

## Litsents ja krediidid

[MIT](../../../LICENSE) © ZTOLH

---

Täiendava teabe, ekraanilõpe ja täieliku dokumentaatsiooni saamiseks [Kinnakeelne lihtsustatud lugemine](../../../README.md)

