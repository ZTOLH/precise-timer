[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Oge A Na - eji Akpaaka

Otu faịlụ, portable, efu-adabere millisecond stopwatch maka Windows. The 11 KB exe na-agba ọsọ na abụọ click na naanị mkpa wuru na.NET Framework 4.x.

## Ihe Ndị Dị Mkpa

- Mmiri nke abụọ ngosi (HH:MM:SS.mmm) kwadoro site Stopwatch / QueryPerformanceCounter, emelitere ọ bụla 8 ms
- Malite / Pause / malitegharịa na-enweghị ọnwụ nke akwakọba oge
- Ihe ndekọ nke agba na-egosi ma oge a kewara ekewa na oge zuru ezu, agba ọhụrụ n'elu
- Tọgharịa mgbe kwụsịrị; akpaaka na-azọpụta ka timer-data.json na omume na ịpụ

## Malite Ngwa ngwa

Download `PreciseTimer.exe` si [Releases](https://github.com/ZTOLH/precise-timer/releases) na abụọ pịa ya.
Wụpụta site na isi iyi site na iji ihe nchịkọta Windows C # wuru (ọ dịghị SDK achọrọ):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Gbaa mbọ hụ na ị na-eme ihe ziri ezi: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (ebipụta `ALL_CHECKS_PASSED`).

## Ihe Ndị A Chọrọ

Windows 10 / 11 (32/64-bit) na.NET Framework 4.x (gụnyere kemgbe Windows 10 1803).

## Ihe odide

- Lap data na-echekwa na `timer-data.json` n'akụkụ exe; zere naanị-agụ nchekwa dị ka `C:\Program Files`.
- Oge elekere anaghị agba ọsọ mgbe e mechiri windo; imeghachi ya na-eme ka oge ikpeazụ a kwụsịrị ịkwụsịtụ laghachi.

## Akwụkwọ ikike & Ebe E Si Nweta

[MIT](../../../LICENSE) © ZTOLH

---

Maka nkọwa ndị ọzọ, nseta ihuenyo na akwụkwọ zuru ezu, lee [Ịgụ Ihe Ndị Dịịrị Ọgụgụ Chinese](../../../README.md)

