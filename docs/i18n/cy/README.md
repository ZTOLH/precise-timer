[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Stopwat milieiliad un-ffeil cludadwy, di-ddibyniaeth ar gyfer Windows. Mae'r exe 11 KB yn rhedeg ar dwbl-glicio a dim ond angen y adeiledig yn. NET Framework 4.x.

## Mae'r nodweddion

- Arddangosfa millisecond (HH:MM:SS.mmm) wedi'i bweru gan Stopwatch / QueryPerformanceCounter, wedi'i adnewyddu bob 8 ms
- Dechrau / Saib / Ailddechrau heb golli amser cronedig
- Recordiad glin yn dangos amser hollt a chyfanswm amser, y glin mwyaf newydd ar ei ben
- Ailosod tra'n seibio; yn arbed yn awtomatig i timer-data.json wrth weithredu ac ymadael

## Dechreuad cyflym

Dadlwythwch `PreciseTimer.exe` o [Datganiadau] (https://github.com/ZTOLH/precise-timer/releases) a chliciwch ddwywaith arno.
Adeiladu o'r ffynhonnell gan ddefnyddio casglwr Windows C # adeiledig (nid oes angen SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Rhedeg gwiriadau ymddygiad: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (prints `ALL_CHECKS_PASSED`).

## Gofynion

Windows 10 / 11 (32 / 64-bit) gyda.NET Framework 4.x (wedi'i gynnwys ers Windows 10 1803).

## Nodynnau

- Mae data lap yn cael ei storio yn `timer-data.json` wrth ymyl yr exe; osgoi ffolderi darllen yn unig fel `C:\Program Files`.
- Nid yw'r cloc yn rhedeg tra bod y ffenestr ar gau; mae ailagor yn adfer yr amser a aeth heibio diwethaf mewn cyflwr saib.

## Cyfarwydded & Credyd

[MIT](../../../LICENSE) © ZTOLH

---

Am fwy o fanylion, lluniau sgrin a chyfrifydrwydd llawn, gweler y [Ystyr geiriau:](../../../README.md)

