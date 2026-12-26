[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# "Denbora zehatza"

Fitxategi bakarra, eramangarria, zero-dependentzia milisegunduko ordulari bat Windowserako. 11 KB exeak klik bikoitza egiten du eta.NET Framework 4.x bakarrik behar du.

## Berezitasunak

- Millisekunduko pantaila (HH:MM:SS.mmm) Stopwatch / QueryPerformanceCounter-ek eragindakoak, 8 ms behin berritzen dena
- Hasi / Gelditu / Jarraitu denbora galdu gabe
- Buelta-grabaketa, denbora zatitua eta denbora osoa erakusten duena.
- Atzeratu etengabe; auto- erreskatatzen da denbora-data.json ekintzetan eta irteeran

## Azkar hasi

Jaitsi `PreciseTimer.exe` [Aldaketa] (https://github.com/ZTOLH/precise-timer/releases) eta klik egin bikoitza.
Sortzeko eraiki Windows C# konpiladorearen bidez (ez dago SDK beharrik):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Jokabide-kontrolak egin: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED` inprimatzen da).

## Beharrezkoak

Windows 10 / 11 (32/64 bit).NET Framework 4.x-ekin (Windows 10 1803tik barne).

## Oharrak

- Lap datuak `timer-data.json`-n gordetzen dira exe ondoan; saihestu irakurgai soilik diren karpetak, hala nola `C:\Program Files`.
- Ordua ez da martxan jartzen leihoa itxita dagoenean; berriro irekitzeak atzeratzen du azken denbora.

## Lizentzia eta kredituak

ZTOLH, ZTOLh eta ZTOLHA.

---

Informazio gehiago, pantaila-irudiak eta dokumentazio osoa [Txinatar Hizkuntza Sinplifikatuaren Irakurketa](../../../README.md)

