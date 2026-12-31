[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Прецизни тајмер

Једино-датотека, преносни, нула-зависност милисекундни стоп часовник за Виндовс.

## Особине

- Милисекундни дисплеј (HH:MM:SS.mmm) који се покреће стопчатом / QueryPerformanceCounter-ом, а обнавља се сваких 8 ms
- Почетак / пауза / настављање без губитка акумулираног времена
- Запис круга који приказује и раздвојено време и укупно време, најновије кругове на врху
- Поновно постављање док је паузирано; аутоматско чува на тајмер-дата.јсон за акције и излазак

## Брзо почетак

Преузмите `PreciseTimer.exe` са [Releases](https://github.com/ZTOLH/precise-timer/releases) и двоструко кликните на њега.
Изградња из извора користећи уграђени Windows C # компилатор (не захтева SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Извршите контроле понашања: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (издаје `ALL_CHECKS_PASSED`).

## Требовања

Виндовс 10 / 11 (32/64-битни) са.НЕТ Фрејмворком 4.x (укључен од Виндовса 10 1803).

## Примете

- Подаци о лапу се чувају у `timer-data.json` поред exe-а; избегавајте фолдере само за читање као што је `C:\Program Files`.
- Часовник не ради док је прозор затворен; поновно отварање враћа последње протекло време у паузираном стању.

## Лицензије и кредити

[MIT](../../../LICENSE) © ЗТОЛХ

---

За више детаља, скриншотове и потпуну документацију погледајте [Попуна уопштено кинеско читање](../../../README.md)

