[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Een eendrije, portabiel, zero-afhankelijk milliseconde-stopwatch foar Windows. De 11 KB exe werkt op dubbelklik en besjikte de inbouwde.NET Framework 4.x.

## Funksjes

- Milliseconde weergif (HH:MM:SS.mmm) op grond vaan Stopwatch / QueryPerformanceCounter, verfrisje elke 8 ms
- Start / Paas / Herstart zyn gein verlies vaan opgesjouwde tijde
- Lap-opslag met beide split- en totale tijde, de nieuwste lap op boven
- Reset wier paas; auto-slaat in timer-data.json op acties en uitgang

## Snelstart

Neet `PreciseTimer.exe` vaan [Releases](https://github.com/ZTOLH/precise-timer/releases) en dubbelklik op ‘t.
Biege vaan bruoke met de inbouwde Windows C# compiler (gein SDK nodig):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Loep gedragingscontroles: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (printe `ALL_CHECKS_PASSED`).

## Fersiken

Windows 10 / 11 (32/64-bit) me.NET Framework 4.x (inbegrepen sje de Windows 10 1803).

## Notysje

- Lapdata is opgezette in `timer-data.json` nei de exe; vermyt lees-alleen mappes zoe `C:\Program Files`.
- De klok werkt neet wier de venster sliep; heropend herstelt de laaste verlopte tijde in paasstaat.

## Lisinsje en tankbewiis

[MIT](../../../LICENSE) © ZTOLH

---

Foar mear details, skermfoljekopyen en folsleine dokumintaasje sjoch de [Folslein ienfâldich Sjineesk READMEName](../../../README.md)

