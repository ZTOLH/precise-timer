[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Ordutegi zehatza

Fitxategi bakarreko, eramangarri eta zero mendekotasuneko milisegundoko kronometroa Windows-erako.

## Berezitasunak

- Milisegundoko erakusketa (HH:MM:SS.mmm) Stopwatch / QueryPerformanceCounter-ekin funtzionatzen du, 8 ms-tik behin eguneratuta
- Hasiera / Gelditu / Jarraitu
- Biraren grabaketa, denbora zatitua eta denbora osoa erakusten dituena, azken biraren aurretik.
- Berriz ezartzea geldituta dagoen bitartean; automatikoki gordetzen da timer-data.json ekintzetan eta irteeran

## Azkar hasi

Deskargatu `PreciseTimer.exe` [Askatzeak] eta egin bi klik.
Sorburutik eraiki Windows C# konpiladorea erabiliz (ez da SDK beharrezkoa):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Jarrera-kontrol bat egin: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED` inprimatzen du).

## Beharrezkoak

Windows 10 / 11 (32/64 bit).NET Framework 4.x-arekin (Windows 10 1803tik aurrera barne hartzen da).

## Oharrak

- Lap datua `timer-data.json`n gordetzen da, exe-ren ondoan; irakurketa bakarrik egiteko karpetak saihestu, hala nola `C:\Program Files`.
- Leihoa itxita dagoenean erlojua ez da martxan jartzen; berriro irekitzeak etenaren egoeran iragan den azken denbora berreskuratzen du.

## Lizentzia eta kredituak

[MIT]LICENSE) © ZTOLH (euskerazko:

---

Informazio gehiago, pantaila-irudiak eta dokumentazio osoa [Txinatar Hizkuntza Sinplifikatuaren Irakurketa](../../../README.md)

