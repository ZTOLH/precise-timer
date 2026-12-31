[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Mìr an t-sùil, àrd-àird, gu bheil a’ chlàr dòcha, a’ fàiltean nan mìr deach do Windows. Tèar na 11 KB exe a’ fàiltean i dhuine agus a’ fàiltean.NET Framework 4.x a’ chleas.

## Feartan

- Mìr nan mìr (HH:MM:SS.mmm) a’ chlùs a’ bheil a’ Stopwatch / QueryPerformanceCounter, a’ fàiltean i 8 ms
- Cuir in iomtach, dèan annamh, agus dèan annamh gu bheil a’ fàiltean a’ chlùs
- Cìr a’ fàiltean a’ chlùs, a’ fàiltean a’ chlùs agus a’ fàiltean a’ chlùs, a’ chlùs a’ chlùs i dtigh
- Cuir in iomtach gu bheil a’ fàiltean; a’ fàiltean a’ chlùs i nàdar a’ chlùs agus a’ fàiltean

## Tòisich luath

Dòcha `PreciseTimer.exe` do [Releases](https://github.com/ZTOLH/precise-timer/releases) agus dèan annamh i dhuine.
Buidhe an t-sùil gu bheil a’ Windows C# compiler (gu bheil a’ SDK a’ fàiltean):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Cuir in iomtach a’ fàiltean: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (a’ fàiltean `ALL_CHECKS_PASSED`).

## Riatanasan

Windows 10 / 11 (32/64-bit) gu bheil a’.NET Framework 4.x (a’ chleas i gceàr Windows 10 1803).

## Notaichean

- A’ fàiltean a’ chlùs a’ chlùs i nàdar `timer-data.json` agus a’ chlùs; dèan annamh a’ fàiltean a’ chlùs gu bheil a’ fàiltean.
- A’ chlùs a’ fàiltean gu bheil a’ fàiltean gu bheil a’ fàiltean; dèan annamh a’ fàiltean a’ chlùs agus a’ fàiltean.

## Cead & Crìdean

[MIT](../../../LICENSE) © ZTOLH

---

Airson tuilleadh mionaideach, dealbh-sgrìn agus sgrìobhainn iomlan, faic an [Còmhlan le bhith a 'leughadh Sìneach sìmplidh](../../../README.md)

