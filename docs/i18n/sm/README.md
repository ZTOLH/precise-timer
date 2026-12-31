[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Taimi tonu

O se faila e tasi, feaveaʻi, zero-faalagolago i le millisecond stopwatch mo Windows. O le 11 KB exe e faʻatautaia i luga o le kiliki lua ma naʻo le manaʻomia o le fausiaina.NET Framework 4.x.

## Vaega

- Faʻaaliga o le millisecond (HH: MM: SS.mmm) faʻamalosia e le Stopwatch / QueryPerformanceCounter, faʻafouina uma 8 ms
- Amata / Taofi / Toe amata e aunoa ma le aveesea o le taimi faaputuputu
- O le lap recording o loʻo faʻaalia uma ai taimi vaeluaina ma le aofaʻi o taimi, o le lap fou i luga
- Toe setiina ao taofia; otometi lava ona faasaoina e timer-data.json i gaoioiga ma le ulufafo

## Amata vave

Sii mai le `PreciseTimer.exe` mai le [Releases](https://github.com/ZTOLH/precise-timer/releases) ma faalua ona kiliki i ai.
Fausia mai le punavai e faaaoga ai le fausia-i Pupuni C # compiler (e leai se SDK manaomia):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Faʻatautaia amioga faʻataʻitaʻi: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (lolomiina `ALL_CHECKS_PASSED`).

## Manaoga

Windows 10 / 11 (32/64-bit) ma.NET Framework 4.x (aofia ai talu mai le Windows 10 1803).

## Faʻamatalaga

- Lap faamatalaga o loo teuina i `timer-data.json` sosoo ai ma le exe; aloese mai faitau-na faila e pei o `C:\Program Files`.
- O le uati e lē tamoʻe pe a tapunia le faamalama; toe tatalaina restores le taimi mulimuli ua mavae i tulaga taofi.

## Laisene & Faaunetupe

[MIT](../../../LICENSE) © ZTOLH

---

Mo nisi faamatalaga, screenshots ma pepa aloaia atoa, vaai i le [Faitau atoa o le gagana Saina ua faafaigofieina](../../../README.md)

