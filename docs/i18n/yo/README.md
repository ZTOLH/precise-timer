[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Àkókò tí ó ṣe pàtó

A-kan faili, portable, zero-dependence millisecond stopwatch fun Windows. Awọn 11 KB exe nṣiṣẹ lori double-tẹ ati ki o nikan nilo awọn itumọ ti.NET Framework 4.x.

## Àwọn Àmì

- Àfihàn millisecond (HH:MM:SS.mmm) tí ó ní ètò ìṣó dídákẹ́ / QueryPerformanceCounter, tí a máa ń sọ di titun ní gbogbo 8 ms
- Bẹrẹ / Duro / Tún bẹrẹ pẹlu ko si pipadanu akoko ti o ṣajọ
- Àkọsílẹ̀ ìyí tí ó ń fi àkókò àti iye ìgbà hàn, ìyí tuntun lókè
- Ṣiṣatunṣe nigba ti a da duro; fipamọ-ara si timer-data.json lori awọn iṣe ati jade

## Ẹsẹ̀kẹsẹ̀ Yí Iṣẹ́ Dání

Ṣe igbasilẹ `PreciseTimer.exe` lati [Releases] ((https://github.com/ZTOLH/precise-timer/releases) ki o tẹ ẹ lẹẹmeji.
Ṣẹda lati orisun nipa lilo Windows C# compiler ti a ṣe sinu (ko si SDK ti o nilo):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Ṣiṣe awọn ayẹwo ihuwasi: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (awọn titẹ sita `ALL_CHECKS_PASSED`).

## Àwọn Ohun Tí A Nílò

Windows 10 / 11 (32/64-bit) pẹlu.NET Framework 4.x (ti o wa lati igba ti Windows 10 1803).

## Àwọn àlàyé

- Awọn data lap ti wa ni fipamọ ni `timer-data.json` lẹgbẹẹ exe; yago fun awọn folda kika nikan bii `C:\Program Files`.
- Aago náà kì í ṣiṣẹ nígbà tí fèrèsé bá ti pa; ṣíṣí i padà máa ń dá àkókò tó kọjá padà ní ipò ìdákẹ́lẹ̀.

## Ètò àti Àǹfààní

[MIT]{LICENSE} © ZTOLH

---

Fún ìsọfúnni síwájú sí i, àwọn àwòrán àpapọ̀ àti ìwé tó kún fún ẹ̀rí, wo [ÀWỌN Ẹ̀SÍ TÓ WÒ DÁKÙTÚ Lórí èdè Ṣáínà](../../../README.md)

