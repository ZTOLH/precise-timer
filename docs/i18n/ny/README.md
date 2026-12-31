[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Nthawi Yodziwika

A limodzi-file, kunyamula, zero-kudalira millisecond stopwatch kwa Mawindo. The 11 KB exe amayenda pa iwiri pitani ndipo yekha amafuna anamanga-mu.NET M'chilamulo 4.x.

## Zinthu Zake

- Chiwonetsero cha millisecond (HH: MM: SS.mmm) choyendetsedwa ndi Stopwatch / QueryPerformanceCounter, chatsopano 8 ms iliyonse
- Yambani / Imani / Pitirizani popanda kutaya nthawi yochuluka
- Kujambula kwa liwiro kusonyeza nthawi yogawidwa ndi nthawi yonse, liwiro laposachedwa pamwamba
- Bwezerani pamene anaima; auto-amasunga kuti timer-data.json pa zochita ndi kuchoka

## Yambani Mwamsanga

Tsitsani `PreciseTimer.exe` kuchokera ku [Releases] ((https://github.com/ZTOLH/precise-timer/releases) ndipo dinani kawiri.
Pangani kuchokera ku gwero pogwiritsa ntchito Windows C # compiler (palibe SDK yofunikira):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Kuthamanga khalidwe macheke: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (masindikizo `ALL_CHECKS_PASSED`).

## Zofunika

Mawindo 10 / 11 (32/64-bit) ndi.NET Framework 4.x (kuphatikizapo kuyambira Windows 10 1803).

## Zosonyeza

- Lap deta kusungidwa mu `timer-data.json` pafupi ndi exe; kupewa kuwerenga kokha zikwatu monga `C:\Program Files`.
- Wotchiyo siigwira ntchito pamene zenera latsekedwa; kutsegulanso kumabwezeretsa nthaŵi yomaliza imene inatha m'malo oletsedwa.

## Chilolezo & Zopatsidwa

[MIT]{LICENSE} © ZTOLH

---

Kuti mudziwe zambiri, zithunzi ndi zolemba zonse, onani [Kuwerenga Kachichepere Kokwanira](../../../README.md)

