[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Windowseko millisekundoko stopwatches bat, fita batzuk ditu eta zero dependentzia du. 11 KBeko exeak bidez jokatzen dago eta.NET Framework 4.xa behar du.

## Berezitasunak

- Millisekundoko erabiltzailea (HH:MM:SS.mmm) Stopwatch / QueryPerformanceCounterarekin, 8 ms-tan berrirez sortzen da
- Hasi / Sustatu / Berrezarri, ez dagoeneko zeharkatutako denbora irabazi.
- Laprekordak erabiltzailea eta denbora globala erakusten ditu, zeharkatutakoak aurrekoan dago.
- Sustatuta dagoenean berriro zerbitzu; automatikoki gorde daiteke timer-data.json fita batean ekintzak eta itzultzeko.

## Azkar hasi

[Eginkortasunak](https://github.com/ZTOLH/precise-timer/releases) deskargatu `PreciseTimer.exe` eta bihurtu.
Zerbitzua sortzeko, Windowseko C# kompiladorea erabili (SDK ez dago behar):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Eginkortasunen egiazko egitura: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED` irakurri).

## Beharrezkoak

Windows 10 / 11 (32/64 bit).NET Framework 4.xa (Windows 10 1803tik aurrera sortua).

## Oharrak

- Lap datuak exearen gainean `timer-data.json` fita batean gordetzen dira; zeharkatutako mapenak, zeharkatutakoak izango dituzte.
- Aurrekoan dagoeneko ez da egitea; itzultzeko, denbora zeharkatuta berriro sortzen da.

## Lizentzia eta kredituak

[MIT](../../../LICENSE) © ZTOLH

---

Informazio gehiago, pantaila-irudiak eta dokumentazio osoa [Txinatar Hizkuntza Sinplifikatuaren Irakurketa](../../../README.md)

