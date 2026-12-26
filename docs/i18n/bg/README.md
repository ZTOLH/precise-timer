[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Еднофайлов преносим милисекунден хронометър без зависимости за Windows. Изпълнимият файл от 11 KB се стартира с двойно щракване и изисква само вградения .NET Framework 4.x.

## Основни функции

- Милисекунден дисплей (HH:MM:SS.mmm) на база Stopwatch / QueryPerformanceCounter, обновяван на всеки 8 ms
- Старт / Пауза / Продължаване без загуба на натрупаното време
- Запис на обиколки с междинно и общо време, най-новата обиколка отгоре
- Нулиране при пауза; автоматично запазване в timer-data.json при действия и затваряне

## Бърз старт

Изтеглете `PreciseTimer.exe` от [Releases](https://github.com/ZTOLH/precise-timer/releases) и щракнете два пъти.
Компилирайте от изходния код с вградения C# компилатор на Windows (не е нужен SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Изпълнете проверките на поведението: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (отпечатва `ALL_CHECKS_PASSED`).

## Системни изисквания

Windows 10 / 11 (32/64-битов) с .NET Framework 4.x (вграден от Windows 10 1803).

## Бележки

- Данните за обиколките се пазят в `timer-data.json` до exe файла; избягвайте папки само за четене като `C:\Program Files`.
- Часовникът не тича, докато прозорецът е затворен; при повторно отваряне се възстановява последното изтекло време в пауза.

## Лиценз и признание

[MIT](../../../LICENSE) © ZTOLH

---

За всички подробности, екранни снимки и технически бележки вижте [Пълна документация на китайски](../../../README.md)

