[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Te wāhitau tika

He kōnae kotahi, kawe, kore-whakamahinga millisecond stopwatch mō Windows. rere te 11 KB exe i runga i pāwhiri-rua, me anake hiahia te hanga-i roto i.NET Framework 4.x.

## Ngā āhuatanga

- Whakaaturanga mirisēkona (HH: MM: SS.mmm) e whakahaeretia ana e te Stopwatch / QueryPerformanceCounter, ka whakahou i ia 8 ms
- Tīmata / Whakatārewatia / Whakahou me te kore ngaro o te wā i kohia
- Ko te tuhi o te huringa e whakaatu ana i te wa wehe me te waa katoa, ko te huringa hou kei runga
- Whakahokia i te wa e tu ana; ka penapena aunoa ki te timer-data.json i nga mahi me te putanga

## Te Tīmata Tere

Tikiake `PreciseTimer.exe` i [Releases] ((https://github.com/ZTOLH/precise-timer/releases) ka pāwhiri rua ki reira.
Hangaia mai i te putake ma te whakamahi i te kaiwhakamaori C # Windows whakauru (kaore e hiahiatia he SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Whakahaerehia nga tirotirohanga whanonga: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (tuhi `ALL_CHECKS_PASSED`).

## Ngā whakaritenga

Windows 10 / 11 (32/64-bit) me.NET Framework 4.x (i whakaurua mai i te Windows 10 1803).

## Ngā mōhiohio

- Kei te penapenahia nga raraunga o te kopae ki `timer-data.json` i te taha o te exe; karo i nga kōpaki panui-anake penei i te `C:\Program Files`.
- E kore e rere te karaka i te wa e kati ana te matapihi; ka whakatuwhera ano ka whakahoki mai i te waa whakamutunga kua pahemo i roto i te ahua tuuturu.

## Raihana & Ngā Kaupapa

[MIT](../../../LICENSE) © ZTOLH

---

Mō ētahi atu taipitopito, pikitia me te tuhinga katoa, tirohia te [TE Pānui Kīngari Whakapaipai](../../../README.md)

