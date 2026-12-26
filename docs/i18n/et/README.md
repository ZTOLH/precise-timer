[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Täpsed ajad

Üksfaili, kantav ja null-alaline millisekundiline stopwatch Windows. 11 KB exe töötab kaheklitsimisega ja vajab ainult sisseehitatud.NET Framework 4.x.

## Eesmärgid

- Millisekundiline näite (HH:MM:SS.mmm) töötab Stopwatch / QueryPerformanceCounter'iga, värskendatakse iga 8 ms
- Alustada / Pauseerida / Alata jätkamine ilma kogutud aja kaotamata
- Lappilõpe, mis näitab nii jagatud aja kui ka kogutööaega, uusima ringi kohal
- Püsitsed pausi all; automaatselt salvitab timer-data.json'i tegevuste ja väljumise kohta

## Kiire algus

Lase `PreciseTimer.exe` alla [Releases](https://github.com/ZTOLH/precise-timer/releases) ja klika kaks korda.
Rakenda allikalt sisseehitatud Windows C# kompileri abil (ei vaja SDK-d):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Käituvushäireid: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (jälgita `ALL_CHECKS_PASSED`).

## Nõuded

Windows 10 / 11 (32/64-bit).NET Framework 4.x (ingil on alates Windows 10 1803)

## Märkused

- Lap-andmed salvestatakse `timer-data.json`'is exe kõrval; vältige ainult lugemise lahendeid nagu `C:\Program Files`.
- Akna suletud ajal kell ei käi; uuesti avamine taastab viimati möödunud aega pausi seisundis.

## Litsents ja krediidid

[MIT](../../../LICENSE) © ZTOLH

---

Täiendava teabe, ekraanilõpe ja täieliku dokumentaatsiooni saamiseks [Kinnakeelne lihtsustatud lugemine](../../../README.md)

