[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZolondolaTimer

A limodzi wapamwamba, kunyamula, zero-kudalira millisecond stopwatch kwa Mawindo. The 11 KB exe amayenda pa iwiri pitani ndipo yekha amafuna anamanga-mu.NET M'chilamulo 4.x.

## Zinthu Zake

- Chiwonetsero cha millisecond (HH: MM: SS.mmm) choyendetsedwa ndi Stopwatch / QueryPerformanceCounter, chatsopano 8 ms iliyonse
- Yambani / Imani / Pitirizani popanda kutaya nthawi yochuluka
- Kujambulidwa kwa liwiro losonyeza nthawi yogawidwa ndi nthawi yonse, liwiro laposachedwa pamwamba
- Kubwezeretsanso pamene paused; auto-amasunga kuti timer-data.json pa zochita ndi kuchoka

## Yambani Mwamsanga

Tsitsani `PreciseTimer.exe` kuchokera ku [Releases] ((https://github.com/ZTOLH/precise-timer/releases) ndipo dinani kawiri.
Kumanga kuchokera gwero ntchito anamanga-mu Mawindo C # kompayila (palibe SDK chofunika):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Kuthamanga khalidwe macheke: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (kusindikiza `ALL_CHECKS_PASSED`).

## Zofunika

Mawindo 10 / 11 (32/64-bit) ndi.NET Framework 4.x (kuphatikizapo kuyambira Windows 10 1803).

## Zosonyeza

- Lap deta kusungidwa mu `timer-data.json` pafupi ndi exe; kupewa kuwerenga kokha zikwatu monga `C:\Program Files`.
- Wotchiyo siigwira ntchito pamene zenera latsekedwa; kutsegulanso kumabwezeretsa nthaŵi yomalizira yomwe yatha mu mkhalidwe wa kuimitsidwa.

## Chilolezo & Zopatsidwa

[MIT] ((LICENSE) © ZTOLH

---

Kuti mudziwe zambiri, zithunzi ndi zolemba zonse, onani [Kuwerenga Kachichepere Kokwanira](../../../README.md)

