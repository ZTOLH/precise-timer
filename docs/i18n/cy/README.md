[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Tîmwr PreciseTimer

Mae'r 11 KB exe yn rhedeg ar dwbl-clicio ac dim ond angen y.NET Framework 4.x wedi'i adeiladu.

## Mae'r nodweddion

- Dangosydd millisecondau (HH:MM:SS.mmm) wedi'i bweru gan Stopwatch / QueryPerformanceCounter, yn cael ei adnewyddu bob 8 ms
- Dechreuwch / Arhoswch / Ailddechrau heb golli amser grynodedig
- Cofnodi'r rownd sy'n dangos yr amser rhannol a'r amser cyfanswm, y rownd diweddaraf ar ben
- Adnewyddu tra'n stopio; yn cadw i timer-data.json ar weithredoedd ac allan

## Dechreuad cyflym

Llwytho i lawr `PreciseTimer.exe` o [Releases] ((https://github.com/ZTOLH/precise-timer/releases) a chlicwch ddwywaith arno.
Adeiladu o ffynhonnell gan ddefnyddio'r cyfieithydd Windows C# a adeiledir (dim angen SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Rhedeg gwiriadau ymddygiad: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (printio `ALL_CHECKS_PASSED`).

## Gofynion

Windows 10 / 11 (32/64-bit) gyda.NET Framework 4.x (yn cael ei gynnwys ers Windows 10 1803).

## Nodynnau

- Mae data lap yn cael ei storio yn `timer-data.json` ger y exe; osgoi ffolderau darllen yn unig fel `C:\Program Files`.
- Nid yw'r cloc yn rhedeg tra bod y ffenestr wedi'i chau; mae ailagor yn adfer yr amser diwethaf a aeth heibio mewn cyflwr ar wahân.

## Cyfarwydded & Credyd

[MIT](../../../LICENSE) © ZTOLH

---

Am fwy o fanylion, lluniau sgrin a chyfrifydrwydd llawn, gweler y [Ystyr geiriau:](../../../README.md)

