[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Taimi tonu

O se faila e tasi, feaveaʻi, zero-faalagolago millisecond stopwatch mo Windows. O le 11 KB exe tamoe i luga o faalua-kiliki ma na manaomia ai le fausia-i.NET Framework 4.x.

## Vaega

- Faaali atu i le millisecond (HH: MM: SS.mmm) afi e Stopwatch / QueryPerformanceCounter, faafouina 8 ms uma
- Amata / Taofi / Toe amata e aunoa ma le aveesea o le taimi faaputuputu
- O le lap recording o loo faaalia ai taimi e vaeluaina ma le taimi atoa, o le lap fou i luga
- Toe setiina ao taofia; otometi lava ona faasaoina i timer-data.json i luga o gaoioiga ma le ulufafo

## Amata vave

Sii mai le `PreciseTimer.exe` mai le [Releases](https://github.com/ZTOLH/precise-timer/releases) ma faalua ona kiliki i ai.
Fausia mai le punavai e faaaoga ai le fausia-i Pupuni C # compiler (e leai se SDK manaomia):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Faʻatautaia amioga faʻamaonia: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (lolomiina `ALL_CHECKS_PASSED`).

## Manaoga

Windows 10 / 11 (32/64-bit) ma le.NET Framework 4.x (ua aofia ai talu mai le Windows 10 1803).

## Faʻamatalaga

- Lap faamatalaga o loo teuina i `timer-data.json` sosoo ai ma le exe; aloese mai faitau-na faila e pei o `C:\Program Files`.
- E lē o toe galue le uati pe a tapuni le faamalama; e toe tatala ai le taimi mulimuli na alu i le tulaga o le taofi.

## Laisene & Faaunetupe

[MIT](../../../LICENSE) © ZTOLH

---

Mo nisi faamatalaga, screenshots ma pepa aloaia atoa, vaai i le [Faitau atoa o le gagana Saina ua faafaigofieina](../../../README.md)

