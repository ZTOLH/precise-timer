[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Üksfailine, lihtsalt kasutatav, null-ühtegi sõltuvusga millisekundite kella Windowsi jaoks. 11 KB.exe töötab kahes korda klõpsamisel ja vajab sisestatud.NET Framework 4.x.

## Eesmärgid

- Millisekundite kuvamine (HH:MM:SS.mmm) Stopwatch / QueryPerformanceCounter toetab, uuendatakse iga 8 ms
- Alustamine / Pausimine / Jätkamine ilma mitte kogutud aja kahjustusteta
- Lap andmed kuvavad kaheksa ajakohaga ning kogu aja, uusim lap üleval
- Reset on võimalik pausis; automaatne salvestamine faili timer-data.json toetab tegevuste ja väljastamise ajal

## Kiire algus

Laadige `PreciseTimer.exe` [Lahendused](https://github.com/ZTOLH/precise-timer/releases) kaudu ja klõpsake sellele.
Koodi loomine allikast kasutades sisestatud Windows C# koodiloomine (vajalik SDK ei ole):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Käivita käitumise kontroll: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (kuvab `ALL_CHECKS_PASSED`).

## Nõuded

Windows 10 / 11 (32/64-bit).NET Framework 4.x (sissehoidud Windows 10 1803 alguses).

## Märkused

- Lap andmed on salvestatud `timer-data.json` kõrval.exe failiga; vältige lugemiseks ainult loetavate kataloogi, näiteks `C:\Program Files`.
- Kella töötmise aeg on lõppu, kui akna on sulgutud; uuesti avatud tagasikäivitab viimase ajaluse aja pausis.

## Litsents ja krediidid

[MIT](../../../LICENSE) © ZTOLH

---

Täiendava teabe, ekraanilõpe ja täieliku dokumentaatsiooni saamiseks [Kinnakeelne lihtsustatud lugemine](../../../README.md)

