[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Un cronometru portabil cu rezoluție la milisecunde, într-un singur fișier și fără dependențe pentru Windows. Executabilul de 11 KB se deschide cu dublu clic și necesită doar .NET Framework 4.x inclus în sistem.

## Funcții principale

- Afișare la milisecunde (HH:MM:SS.mmm) bazată pe Stopwatch / QueryPerformanceCounter, actualizată la fiecare 8 ms
- Pornire / Pauză / Reluare fără pierderea timpului acumulat
- Înregistrare de tururi cu timp parțial și timp total, cel mai recent tur sus
- Resetare în pauză; salvare automată în timer-data.json la acțiuni și la închidere

## Pornire rapidă

Descarcă `PreciseTimer.exe` de la [Releases](https://github.com/ZTOLH/precise-timer/releases) și dă dublu clic.
Construiește din surse cu compilatorul C# încorporat în Windows (nu este nevoie de SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Rulează verificările de comportament: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (afișează `ALL_CHECKS_PASSED`).

## Cerințe de sistem

Windows 10 / 11 (32/64-bit) cu .NET Framework 4.x (inclus începând cu Windows 10 1803).

## Note

- Datele tururilor se salvează în `timer-data.json` lângă exe; evită folderele numai pentru citire precum `C:\Program Files`.
- Ceasul nu rulează cât timp fereastra este închisă; la redeschidere se restaurează ultimul timp scurs în stare de pauză.

## Licență și credite

[MIT](../../../LICENSE) © ZTOLH

---

Pentru detalii complete, capturi de ecran și note tehnice, consultați [Documentație completă în chineză](../../../README.md)

