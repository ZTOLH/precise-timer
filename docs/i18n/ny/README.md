[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Nthawi Yoona

Wotsitsa wa fayilo imodzi, wotumizidwa, wokhala ndi miliseconds zero-dependence kwa Windows. 11 KB exe imayenda ndikudina kawiri ndipo imangotengera.NET Framework 4.x yomangidwa.

## Zinthu Zake

- Kuwonetsera kwa millisecond (HH:MM:SS.mmm) kothandizidwa ndi Stopwatch / QueryPerformanceCounter, kumasinthidwa pa 8 ms iliyonse
- Yambani / Pumulani / Yambitsaninso popanda kutaya nthawi
- Kujambula kwa lap kuwonetsa nthawi yogawidwa ndi nthawi yonse, lap yatsopano pamwamba
- Bwezerani pamene paused; Auto-saves kuti timer-data.json pa zochita ndi kutuluka

## Yambani Mwamsanga

Tsitsani `PreciseTimer.exe` kuchokera ku [Kumasulidwa](https://github.com/ZTOLH/precise-timer/releases) ndi dinani kawiri.
Pangani kuchokera ku gwero pogwiritsa ntchito wopanga C # wa Windows (palibe SDK yofunikira):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Yendetsani zofufuza za khalidwe: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (kusindikiza `ALL_CHECKS_PASSED`).

## Zofunika

Windows 10 / 11 (32/64-bit) yokhala ndi.NET Framework 4.x (yinaphatikizidwa kuyambira Windows 10 1803).

## Zosonyeza

- Lap deta amasungidwa mu `timer-data.json` pafupi exe; kupewa kuwerenga-okha zikwatu monga `C:\Program Files`.
- Nthawi imene wotchiyo ikuyenda ndi yotseguka, nthawi imene inatha.

## Chilolezo & Zopatsidwa

[MIT](../../../LICENSE) © ZTOLH

---

Kuti mudziwe zambiri, zithunzi ndi zolemba zonse, onani [Kuwerenga Kachichepere Kokwanira](../../../README.md)

