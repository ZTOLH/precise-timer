[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# TäpseltTimer

Ühe failiga, kaasaskantav, null-sõltumatu millisekundite aegloom Windows'i jaoks. 11 KB exe töötab topeltkliiga ja vajab ainult sisseehitatud.NET Framework 4.x.

## Eesmärgid

- Millisekundide näitaja (HH:MM:SS.mmm) koos ajamääradega ja QueryPerformanceCounter'iga, mida värskendatakse iga 8 ms järel
- Alustamine / peatamine / jätkamine ilma kogunenud aja kaotuseta
- Sõidu salvestus, mis näitab nii vahe- kui ka koguaega
- Taasta pausi ajal; automaatselt salvestab timer-data.json kui tegevused ja väljumine

## Kiire algus

Laadige `PreciseTimer.exe` alla [Releases] ((https://github.com/ZTOLH/precise-timer/releases) ja klõpsake seda kaks korda.
Koosta lähtekoodiga, kasutades sisseehitatud Windows C# kompailerit (SDK ei ole vajalik):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Käitumine kontrollitakse: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (prints `ALL_CHECKS_PASSED`).

## Nõuded

Windows 10 / 11 (32/64-bitine) koos. NET Framework 4.x-ga (sealhulgas alates Windows 10 1803).

## Märkused

- Läbisõiduandmed salvestatakse `timer-data.json`-is exe kõrval; vältige ainult lugemiseks mõeldud kaustaid, nagu näiteks `C:\Program Files`.
- Akna sulgemisel ei käi kell; uuesti avamisel taastatakse viimased möödunud ajad, kui aken on peatatud.

## Litsents ja krediidid

[MIT](../../../LICENSE) © ZTOLH

---

Täiendava teabe, ekraanilõpe ja täieliku dokumentaatsiooni saamiseks [Kinnakeelne lihtsustatud lugemine](../../../README.md)

