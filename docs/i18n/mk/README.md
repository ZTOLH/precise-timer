[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Пренослива стоперка со единечна датотека, милисекунда со нулта зависност за Windows. 11 KB exe работи со двоен клик и му треба само вградениот.NET Framework 4.x.

## Карактеристики

- Екран од милисекунди (HH:MM:SS.mmm) напојуван од стоперката / QueryPerformanceCounter, освежуван на секои 8 ms
- Почеток / Пауза / Продолжи без губење на акумулираното време
- Снимање круг што ги прикажува и поделеното и вкупното време, најновиот круг на врвот
- Ресетирајте додека е на пауза; автоматски се зачувува на timer-data.json при дејства и излегување

## Брзо започнете

Преземете го `PreciseTimer.exe` од [Releases](https://github.com/ZTOLH/precise-timer/releases) и кликнете двапати на него.
Изградете од извор користејќи го вградениот компајлер на Windows C# (не е потребен SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Извршете проверки на однесувањето: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (печати `ALL_CHECKS_PASSED`).

## Потреби

Windows 10 / 11 (32/64-битни) со.NET Framework 4.x (вклучен од Windows 10 1803).

## Ноти

- Податоците од кругот се зачувани во `timer-data.json` веднаш до exe; избегнувајте папки само за читање како `C:\Program Files`.
- Часовникот не работи додека прозорецот е затворен; повторното отворање го враќа последното поминато време во паузирана состојба.

## Лицензии и кредити

[MIT](../../../LICENSE) © ZTOLH

---

За повеќе детали, снимки на екранот и целосна документација, видете [Пълно опростено кинеско читање](../../../README.md)

