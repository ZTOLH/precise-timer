[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Umwanya w'ukuri

Ni uburyo bwo guhanahana amakuru bw'amasegonda menshi, bukora ku mpapuro imwe gusa.

## Ibimenyetso

- Ikigaragaza amasegonda (HH:MM:SS.mmm) gikoreshwa na Stopwatch / QueryPerformanceCounter, gihindurwa buri 8 ms
- Gutangura / Guhagarika / Gusubiramwo ata gutakaza umwanya w'inyongera
- Ikiringo cafashwe cerekana umwanya wose n'igihe cose, ikigira vuba kiri hejuru
- Gusubizaho igihe gihagaze; bica bizigama ku timer-data.json ku bikorwa no gusohoka

## Gutangura ningoga

Kuramo `PreciseTimer.exe` kuri [Releases](https://github.com/ZTOLH/precise-timer/releases) maze uce ugakoresha ako kamenyetso.
Gushira mu buryo bw'isoko ukoresheje Windows C# compiler (nta SDK ikenewe):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Genzura inyifato: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (imashini yandika `ALL_CHECKS_PASSED`).

## Ibisabwa

Windows 10 / 11 (32/64-bit) ifise.NET Framework 4.x (ishirwa mu migwi kuva Windows 10 1803).

## Amanota

- Amakuru y'umurongo abikwa muri `timer-data.json` iruhande ya exe; wirinde amakarata yo gusoma gusa nka `C:\Program Files`.
- Isaha ntizigenda igihe idirisha ryugaye; gusubira kwugurura bigarukana umwanya uheruka guhera mu gihe c'agacerere.

## Urutonde rw'ibitabu vy'umutsindo

[MIT]{LICENSE} © ZTOLH

---

Ushaka kumenya n'ibindi, amafoto y'icaduka be n'ibitabu vy'ido n'ido, raba [INKURU Y'IGICHINESE YORONDIWE mu buryo bworoshe](../../../README.md)

