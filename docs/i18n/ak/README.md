[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Single-file, portable, zero-dependence millisecond stopwatch ma Windows. 11 KB exe no yɛ adwuma wɔ double-click so na ɛhia.NET Framework 4.x a wɔde ahyɛ mu nkutoo.

## Nneɛma a ɛwɔ hɔ

- Millisecond display (HH:MM:SS.mmm) a wɔde Stopwatch / QueryPerformanceCounter di dwuma, na wɔsan de no siesie 8 ms biara
- Ahyehyεe/gyinabea a w'atwe no adi bere biara
- Lap rekoding a ɛkyerɛ split time ne total time, lap a ɛdi kan wɔ atifi
- Sesa bere a w'agyae no; kora wɔ timer-data.json so wɔ nnwuma ne apue

## Ahyɛase a Ɛtwa Ntɛm

Twe `PreciseTimer.exe` firi [Releases](https://github.com/ZTOLH/precise-timer/releases) so na mia so mprenu.
Yɛ mfitiaseɛ no a wode Windows C# compiler a w'ayɛ mu no di dwuma (Wonnhia SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Run behavior checks: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (prints `ALL_CHECKS_PASSED`).

## Nsεm a wɔde di dwuma

Windows 10 / 11 (32/64-bit) ne.NET Framework 4.x (wɔde firi Windows 10 1803 mu).

## Nkrataa ahodoɔ a etwa sɛ yɛhyehyɛ

- Lap data w'akora no wɔ `timer-data.json` a ɛbɛn exe; twe wo ho firi read-only folders te sɛ `C:\Program Files` ho.
- Bere a w'atow mpomma no mu no, dɔnhwerew no mmobɔ; sɛ wosan bue a, bere a etwa to no bɛsan aba.

## Adwumayɛ ho agyinatuo ne nkontaabu

[MIT](../../../LICENSE) © ZTOLH

---

Sɛ wopɛ nsɛm pii a ɛfa screenshots ne documentation nyinaa ho a, hwɛ [Chinafo Akenkan a Wɔahyɛ no Fɛ](../../../README.md)

