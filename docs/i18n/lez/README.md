[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer — Миллисекунддин таймер

Windows патал сад файлдин, install ва зависимостяр авач миллисекунддин таймер. 11 KB exe кьве сефер клик ягъиз ишлемишда, тек.NET Framework 4.x гъавурда.

## Функциялар

- Миллисекунддин festive (HH:MM:SS.mmm), Stopwatch, 8 ms чине обновляйда
- Башла / Ухуд / Продолжи; ухудна вахт кьунмаз
- Раунддин ва вири вахт, эхинимжи раунд виниз
- Ухуд вахтда reset; `timer-data.json` файлдиз зап(saved) ийида

## Ваддик Башлаву

[Releases](https://github.com/ZTOLH/precise-timer/releases)Distance `PreciseTimer.exe` авай кьве клик ягъиз.
Windows кьилдин csc.exe вай гъилдин чӏалдин чӏечир:=:
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Тест: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED`).

## Талабар

Windows 10 / 11 (32/64 bit),.NET Framework 4.x.

## Кьетӏен ахвар

- `timer-data.json` exe патав ава; `C:\Program Files`Zone поурмаз.
- Пенжере хъthyь вахт czy талаб, экьечиз ухуд гьалдиз эл.query

## Лицензия ва рахмет

[MIT](../../../LICENSE) © ZTOLH

---

Вириrolysis Details, сиретар ва тафсифат патал [Китай чӏалдин сад-сад README](../../../README.md)

