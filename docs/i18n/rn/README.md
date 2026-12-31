[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Umwanya w'ukuri

Ni isaha y'isegonda imwe, ikoreshwa na Windows.

## Ibimenyetso

- Ikigaragaza amasegonda (HH:MM:SS.mmm) gikoreshwa na Stopwatch / QueryPerformanceCounter, gisubirwamwo buri masegonda 8
- Gutangura / Guhagarika / Gusubiramwo ata gutakaza umwanya wuzuye
- Amajwi y'ikiringo yerekana umwanya wose n'igihe cose, ikiringo giheruka kiri hejuru
- Gusubizaho mugihe gihagaze; bica vyizigamira muri timer-data.json ku bikorwa no gusohoka

## Gutangura ningoga

Kuramo `PreciseTimer.exe` kuri [Releases](https://github.com/ZTOLH/precise-timer/releases) hanyuma ukande kabiri.
Gushira mu buryo bw'isoko ukoresheje Windows C# compiler yubatswe (nta SDK isabwa):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Genzura inyifato: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (imashini yandika `ALL_CHECKS_PASSED`).

## Ibisabwa

Windows 10 / 11 (32/64-bit) ifise.NET Framework 4.x (yashirwamwo kuva Windows 10 1803).

## Amanota

- Ibiharuro vy'umurongo w'ibihe bibikwa muri `timer-data.json` iruhande ya exe; niwirinde amadosiye yo gusoma gusa nka `C:\Program Files`.
- Isaha ntizigenda igihe idirisha ryugaye; gusubira kwugurura irasubiza umwanya wa nyuma wamaze mu gihe c'agacerere.

## Urutonde rw'ibitabu vy'umutsindo

[MIT](../../../LICENSE) © ZTOLH

---

Ushaka kumenya n'ibindi, amafoto y'icaduka be n'ibitabu vy'ido n'ido, raba [INKURU Y'IGICHINESE YORONDIWE mu buryo bworoshe](../../../README.md)

