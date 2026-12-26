[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Taimi tonu

O se tasi-file, feaveaʻi, zero-faʻalagolago millisecond stopwatch mo Windows. O le 11 KB exe tamoe i luga o le faalua kiliki ma e na o le fausiaina.NET Framework 4.x manaomia.

## Vaega

- Millisecond display (HH:MM:SS.mmm) afi e Stopwatch / QueryPerformanceCounter, faafouina i le 8 ms
- Amata / Taofi / Toe amata e aunoa ma le faaumatia o taimi
- Faamaumau lap faaalia uma vaevaega taimi ma le taimi atoa, lap fou i luga
- Toe setiina ao taofia; otometi faasaoina i timer-data.json i gaoioiga ma galuega faatino

## Amata vave

Sii mai le `PreciseTimer.exe` mai [Faasaolotoga](https://github.com/ZTOLH/precise-timer/releases) ma kiliki faalua i ai.
Fausia mai le punavai e faʻaaoga ai le fausia-i totonu Windows C # compiler (leai se SDK manaʻomia):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Faʻatino siaki amioga: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (lolomiina `ALL_CHECKS_PASSED`).

## Manaoga

Windows 10 / 11 (32/64-bit) ma.NET Framework 4.x (aofia talu mai le Windows 10 1803).

## Faʻamatalaga

- Lap faamatalaga o loo teuina i `timer-data.json` sosoo ai ma le exe; aloese mai faila e na o le faitauina e pei o `C:\Program Files`.
- E lē tamoʻe le uati a o tapunia le faamalama; e toe tatala ai le taimi na mavae atu i se tulaga ua taofia.

## Laisene & Faaunetupe

[MIT](../../../LICENSE) © ZTOLH

---

Mo nisi faamatalaga, screenshots ma pepa aloaia atoa, vaai i le [Faitau atoa o le gagana Saina ua faafaigofieina](../../../README.md)

