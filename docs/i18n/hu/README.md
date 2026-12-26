[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Egyetlen fájlból álló, hordozható, függőségmentes ezredmásodperc-stopper Windowsra. A 11 KB-os exe dupla kattintással indul, és csak a beépített .NET Framework 4.x-re van szüksége.

## Fő funkciók

- Ezredmásodperces kijelzés (HH:MM:SS.mmm) Stopwatch / QueryPerformanceCounter alapokon, 8 ms-onként frissítve
- Indítás / Szüneteltetés / Folytatás a felhalmozott idő elvesztése nélkül
- Körök rögzítése részidővel és összidővel, a legújabb kör felül
- Visszaállítás szünetben; automatikus mentés a timer-data.json fájlba műveletekkor és bezáráskor

## Gyors indítás

Töltse le a `PreciseTimer.exe` fájlt a [Releases](https://github.com/ZTOLH/precise-timer/releases) oldalról, és kattintson rá duplán.
Fordítsa forráskódból a Windows beépített C# fordítójával (SDK nem szükséges):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Futtassa a viselkedés-ellenőrzéseket: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (kiírja: `ALL_CHECKS_PASSED`).

## Rendszerkövetelmények

Windows 10 / 11 (32/64 bit) .NET Framework 4.x-szel (a Windows 10 1803 óta beépített).

## Megjegyzések

- A köradatok az exe melletti `timer-data.json` fájlban tárolódnak; kerülje az írásvédett mappákat, például a `C:\Program Files`-t.
- Az óra nem fut, amíg az ablak be van zárva; újranyitáskor a legutóbbi eltelt idő szüneteltetett állapotban áll vissza.

## Licenc és köszönetnyilvánítás

[MIT](../../../LICENSE) © ZTOLH

---

A részletekért, képernyőképekért és műszaki megjegyzésekért lásd [Teljes kínai dokumentáció](../../../README.md)

