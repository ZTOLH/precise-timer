[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

A single-file, portable, zero-dependence millisecond stopwatch for Windows. 11 KB exe bɛ boli ni double-click ani a bɛ mako ɲɛ.NET Framework 4.x dɔrɔn de la.

## Fɛɛrɛw

- Milliseconde jirali (HH:MM:SS.mmm) min bɛ baara kɛ ni Stopwatch / QueryPerformanceCounter ye, a bɛ kuran kura di 8ms o 8ms
- Start / Pause / Resume sans perte de temps accumulé
- Lap recording min bɛ split time ni total time fila bɛɛ jira, lap laban bɛ sanfɛ
- Ka segin a kan k'a sɔrɔ a jɔlen don; a bɛ to ka mara timer-data.json la waleyaw ni bɔli senfɛ

## Aw bɛ aw ka baara daminɛ joona

`PreciseTimer.exe` bɔ [Releases](https://github.com/ZTOLH/precise-timer/releases) la ka a digi fila ye.
I ka sɛbɛni kɛ ni Windows C# compiler ye (i tɛ SDK ɲini):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
A kɛcogo sɛgɛsɛgɛ: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (a bɛ `ALL_CHECKS_PASSED` sɛbɛn).

## Kanw ni kanw

Windows 10 / 11 (32/64-bit) ni.NET Framework 4.x (min bɛ sɔrɔ kabini Windows 10 1803).

## Fɛɛrɛ min bɛ fɔ

- Lap data bɛ mara `timer-data.json` la exe kɛrɛfɛ; aw kana kalan- dɔrɔn sɛbɛnw kɛ i n'a fɔ `C:\Program Files`.
- Wati tɛ baara kɛ ni finɛtiri datugulen don; a dayɛlɛli bɛ waati laban segin ka na.

## Lisiɛnsi ni juruw

[MIT]{LICENSE} © ZTOLH

---

Walasa ka kunnafoni wɛrɛw sɔrɔ, screenshots ani sɛbɛn ɲɛ K'a lajɛ [Kɛnɛya kalancogo nɔgɔman](../../../README.md)

