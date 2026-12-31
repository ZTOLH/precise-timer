[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Te Taumata Pūtake

He kōnae kotahi, kawe, kore-whakamahinga milliseconds waihanga mō Windows. Ko te 11 KB exe rere i runga i te pāwhiri rua, me te hiahia anake i roto i te.NET Framework 4.x hanga-i roto.

## Ngā āhuatanga

- Whakaaturanga millisecond (HH:MM:SS.mmm) e whakahaerehia ana e Stopwatch / QueryPerformanceCounter, ka whakahoutia ia 8 ms
- Tīmata / Whakamutua / Whakahou me te kore e ngaro i te wa kua whakahoutia
- Te tuhi o te raupapa e whakaatu ana i te waa wehe me te wa katoa, te raupapa hou kei runga
- Whakahoutia i te wa e pau ana; Ka penapena aunoa ki timer-data.json mo nga mahi me te putanga

## Te Tīmata Tere

Tikiake `PreciseTimer.exe` i [Releases](https://github.com/ZTOLH/precise-timer/releases) ka pāwhiri rua ki reira.
Hanga i te pūtake mā te whakamahi i te pūtukatuka C # Windows (kaore he SDK e hiahiatia ana):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Whakamahia nga arotake whanonga: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (putanga `ALL_CHECKS_PASSED`).

## Ngā whakaritenga

Windows 10 / 11 (32/64-bit) me te.NET Framework 4.x (i whakaurua mai i te Windows 10 1803).

## Ngā mōhiohio

- Kei te rokiroki ngā raraunga lap i roto i `timer-data.json` e taha ana ki te exe; karo i ngā kōpaki pānui anake pēnei i a `C:\Program Files`.
- Kaore te karaka e whakahaere i te wa e kati ana te matapihi; ka whakahoki mai te whakatuwheratanga i te waa whakamutunga i pahure ake i roto i te ahua o te tūru.

## Raihana & Ngā Kaupapa

[MIT](../../../LICENSE) © ZTOLH

---

Mō ētahi atu taipitopito, pikitia me te tuhinga katoa, tirohia te [TE Pānui Kīngari Whakapaipai](../../../README.md)

