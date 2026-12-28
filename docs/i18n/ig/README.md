[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Nkọwapụta oge

Otu faịlụ, obere, zero-dependence millisecond stopwatch maka Windows. 11 KB exe na-agba ọsọ na okpukpu abụọ ma chọọ naanị.NET Framework 4.x wuru n'ime.

## Ihe Ndị Dị Mkpa

- Ngosipụta millisecond (HH: MM: SS.mmm) kwadoro site na Stopwatch / QueryPerformanceCounter, emelitere kwa 8 ms
- Malite / kwụsịtụ / maliteghachi na-enweghị ọnwụ nke akwakọba oge
- Ndekọ okirikiri na-egosi ma oge nkewa na oge zuru ezu, ọhụụ kachasị ọhụrụ n'elu
- Tọgharia mgbe a kwụsịtụrụ; na-echekwa onwe ya na timer-data.json na omume na ọpụpụ

## Malite Ngwa ngwa

Budata `PreciseTimer.exe` site na [Releases] ((https://github.com/ZTOLH/precise-timer/releases) wee pịa ya ugboro abụọ.
Mepụta site na isi iyi iji Windows C # compiler wuru (enweghị SDK achọrọ):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Gbaa nyocha omume: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (bipụta `ALL_CHECKS_PASSED`).

## Ihe Ndị A Chọrọ

Windows 10 / 11 (32/64-bit) na.NET Framework 4.x (gụnyere kemgbe Windows 10 1803).

## Ihe odide

- A na-echekwa data lap na `timer-data.json` n'akụkụ exe; zere nchekwa naanị agụ dị ka `C:\Program Files`.
- Elekere anaghị agba ọsọ mgbe windo mechiri emechi; imeghe ọzọ weghachite oge ikpeazụ agafeela na steeti kwụsịtụrụ.

## Akwụkwọ ikike & Ebe E Si Nweta

[MIT](../../../LICENSE) © ZTOLH

---

Maka nkọwa ndị ọzọ, nseta ihuenyo na akwụkwọ zuru ezu, lee [Ịgụ Ihe Ndị Dịịrị Ọgụgụ Chinese](../../../README.md)

