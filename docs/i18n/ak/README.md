[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Single-file, portable, zero-dependence millisecond stopwatch ma Windows. 11 KB exe no yɛ adwuma wɔ double-click so na ɛhia.NET Framework 4.x a wɔde ahyɛ mu nkutoo.

## Nneɛma a ɛwɔ hɔ

- Millisecond display (HH:MM:SS.mmm) a wɔde Stopwatch / QueryPerformanceCounter di dwuma, na wɔsan de no ba biara 8 ms
- Abɔ/gyina mu/san bɔ bere a wonhweree no
- Lap rekod a ɛkyerɛ split time ne total time, lap a ɛdi kan wɔ atifi
- Sesa bere a wɔagyae; kora wɔ timer-data.json so wɔ dwumadie ne apue

## Ahyɛase a Ɛtwa Ntɛm

Twe `PreciseTimer.exe` firi [Releases](https://github.com/ZTOLH/precise-timer/releases) so na mia no so mprenu.
Yɛ mfidie no firi source a Windows C# compiler a wɔasi mu (wɔnnhia SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Run behavior checks: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (prints `ALL_CHECKS_PASSED`).

## Nsεm a wɔde di dwuma

Windows 10 / 11 (32/64-bit) a.NET Framework 4.x (wɔde firi Windows 10 1803 mu).

## Nkrataa ahodoɔ a etwa sɛ yɛhyehyɛ

- Lap data wͻkora no `timer-data.json` a ɛbɛn exe; twe wo ho firi read-only folder te sε `C:\Program Files`.
- Saa bere no, sɛ w'atow mfɛnsere no mu a, na ɛdidi; sɛ wosan bue a, ɛbɛsan de nea etwa to a ɛbaa so wɔ bere a wɔtwaa ho no aba.

## Adwumayɛ ho agyinatuo ne nkontaabu

[MIT]{LICENSE} © ZTOLH

---

Sɛ wopɛ nsɛm pii a ɛfa screenshots ne documentation nyinaa ho a, hwɛ [Chinafo Akenkan a Wɔahyɛ no Fɛ](../../../README.md)

