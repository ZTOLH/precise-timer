[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Ɔfa baako, portable, zero-dependence millisecond stopwatch ma Windows. 11 KB exe yɛ a twe twe twe twe na ɛhia.NET Framework 4.x nko ara.

## Nneɛma a ɛwɔ hɔ

- Millisecond display (HH:MM:SS.mmm) a wɔde Stopwatch / QueryPerformanceCounter hyɛ, na wɔsan yɛ no foforɔ biara 8 ms
- Fi ase / Pause / Kɔ so yɛ adwuma a w'antumi nnye bere
- Ɔfã a ɛkyerɛ sɛ wɔkyekyɛɛ bere no nyinaa ne bere a wɔde yɛɛ adwuma nyinaa, ɔfã foforo a ɛwɔ atifi hɔ
- Fa no to hɔ berɛ a wɔasiesie; auto-saves to timer-data.json on actions and exit

## Ahyɛase a Ɛtwa Ntɛm

Twe `PreciseTimer.exe` fi [Releases](https://github.com/ZTOLH/precise-timer/releases) hɔ na to so abien.
Fa firi ntoasoɔ no so yɛ adwuma fa Windows C# compiler a ɛwɔ mu (nhia SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Yɛ suban ho nhwehwɛmu: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (prints `ALL_CHECKS_PASSED`).

## Nsεm a wɔde di dwuma

Windows 10 / 11 (32/64-bit) a.NET Framework 4.x (wɔaka ho afiri Windows 10 1803)

## Nkrataa ahodoɔ a etwa sɛ yɛhyehyɛ

- Lap data wɔ `timer-data.json` a ɛbɛn exe no; twe wo ho fi nkenkan-nkekafo folders te sɛ `C:\Program Files` ho.
- Bere a wɔato mfɛnsere no, dɔnhwerew no nnyɛ adwuma; sɛ woasan abue a, ɛma bere a etwa to a atwam no san ba.

## Adwumayɛ ho agyinatuo ne nkontaabu

[MIT](../../../LICENSE) © ZTOLH

---

Sɛ wopɛ nsɛm pii a ɛfa screenshots ne documentation nyinaa ho a, hwɛ [Chinafo Akenkan a Wɔahyɛ no Fɛ](../../../README.md)

