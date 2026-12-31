[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer (sεbεnni)

A ye file kelen, portable, miliseconde-ni-koun-taama-nôgonféin stopwatch for Windows. 11 KB exe bé boli double-click la ani a bè.NET Framework 4.x de fè.

## Fɛɛrɛw

- A bɛ mililisegondɔn jira (HH:MM:SS.mmm) min bɛ baara kɛ ni Stopwatch / QueryPerformanceCounter ye, a bɛ kuran kuraw sɔrɔ 8 ms o 8 ms
- Daminɛ / Yɛlɛn / K'i To a kan ni waati ma tunun
- Lap rikɔdi min bɛ tila ka waati tilan ani waati bɛɛ jira, lap kura bɛ sanfɛ
- Ka segin a kan k'a to a bɛ jɔ; ka a yɛrɛ kisi timer-data.json la waleyaw ni bɔli senfɛ

## Aw bɛ aw ka baara daminɛ joona

`PreciseTimer.exe` bɔ [Releases](https://github.com/ZTOLH/precise-timer/releases) la ka a digi fila ye.
Ka bɔyɔrɔ dilan ni Windows C# sɛbɛrikɛla ye (SDK tɛ mako ɲɛ):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Ka jogow sɛgɛsɛgɛ: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (ka `ALL_CHECKS_PASSED` sɛbɛn).

## Kanw ni kanw

Windows 10 / 11 (32/64-bit) ni.NET Framework 4.x (min bɛ sɔrɔ kabini Windows 10 1803).

## Fɛɛrɛ min bɛ fɔ

- Lap data bɛ mara `timer-data.json` la exe kɛrɛfɛ; aw kana kalan- dɔrɔn sɛbɛnw kɛ i n'a fɔ `C:\Program Files`.
- Wati tɛ baara kɛ ni fenɛtiri datugulen don; a dayɛlɛli bɛ waati labanw segin u nɔ na.

## Lisiɛnsi ni juruw

[MIT]{LICENSE} © ZTOLH

---

Walasa ka kunnafoni wɛrɛw sɔrɔ, screenshots ani sɛbɛn ɲɛ K'a lajɛ [Kɛnɛya kalancogo nɔgɔman](../../../README.md)

