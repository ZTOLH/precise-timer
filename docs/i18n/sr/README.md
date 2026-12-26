[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Прецизни временски период

Једини фајл, преносиви, нуло зависност милисекундни часовник за Виндовс. 11 KB exe се покреће на двоструком кликну и само треба уграђен.NET Framework 4.x.

## Особине

- Милисекундни дисплеј (HH:MM:SS.mmm) захранван Stopwatch / QueryPerformanceCounter, обновљен сваких 8 мс
- Почетак / Пауза / Пронављање без губитка натрупаног времена
- Запис круга који показује и подељено време и укупно време, најновији круг на врху
- Ресетира се док је пауза; аутоматски спасује на тајмер-data.json на акцијама и излазу

## Брзо почетак

Скажите `PreciseTimer.exe` из [Releases](https://github.com/ZTOLH/precise-timer/releases) и двојно кликните на њега.
Изградите из извора користећи уграђени компилатор Windows C# (не захтева се SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Изведите провере понашања: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (одпечатци `ALL_CHECKS_PASSED`).

## Требовања

Виндовс 10 / 11 (32/64-бита) са.NET Framework 4.x (уключен од Виндовса 10 1803).

## Примете

- Додаци о лапу се чувају у `timer-data.json` поред exe-а; избегавајте папки само за читање као што је `C:\Program Files`.
- Часовник не ради док је прозор затворен; поново отварање враћа последњи протекли временски период у паузовом стању.

## Лицензије и кредити

[MIT](../../../LICENSE) © ZTOLH

---

За више детаља, скриншотове и потпуну документацију погледајте [Попуна уопштено кинеско читање](../../../README.md)

