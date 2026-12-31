[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Fitxategi bakarreko, eramangarria, zero mendekotasuneko milisegundoko kronometroa Windows-erako. 11 KB exe-a klik bikoitzarekin exekutatzen da eta.NET Framework 4.x integratua bakarrik behar du.

## Berezitasunak

- Milisegunduko pantaila (HH:MM:SS.mmm) Kronometroak / QueryPerformanceCounter-ek bultzatuta, 8 ms behin freskatzen da
- Hasi / Eten / Berrekin pilatutako denbora galdu gabe
- Itzuliaren grabaketa denbora zatitua eta denbora osoa erakusten du, itzuli berriena gainean
- Berrezarri pausatuta dagoen bitartean; automatikoki gordetzen du timer-data.json ekintzetan eta irtetean

## Azkar hasi

Deskargatu `PreciseTimer.exe` [Oharra]-tik (https://github.com/ZTOLH/precise-timer/releases) eta egin klik bikoitza.
Sortu iturburutik Windows C# konpilatzailea erabiliz (ez da SDKrik behar):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Exekutatu portaera-egiaztapenak: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED` inprimatzen du).

## Beharrezkoak

Windows 10 / 11 (32/64 biteko).NET Framework 4.x-rekin (Windows 10 1803-tik barne).

## Oharrak

- Itzulitako datuak exearen ondoan `timer-data.json`n gordetzen dira; saihestu irakurtzeko soilik diren karpetak, esate baterako, `C:\Program Files`.
- Erlojuak ez du martxan leihoa itxita dagoen bitartean; berriro irekitzeak pausatuta dagoen egoeran igarotako azken denbora berreskuratzen du.

## Lizentzia eta kredituak

[MIT](../../../LICENSE) © ZTOLH

---

Informazio gehiago, pantaila-irudiak eta dokumentazio osoa [Txinatar Hizkuntza Sinplifikatuaren Irakurketa](../../../README.md)

