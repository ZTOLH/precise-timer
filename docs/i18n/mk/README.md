[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Прецизентиметар

Еднофайловен, преносим, на нула зависност милисекунден часовник за Windows. 11 KB exe се работи со двоен клик и само треба вградена.NET Framework 4.x.

## Карактеристики

- Дисплеј од милисекунди (HH:MM:SS.mmm) со ток на Stopwatch / QueryPerformanceCounter, обновува се на секои 8 ms
- Започнете / Паузајте / Продолжувајте без губење на акумулиран време
- Запишувањето на кругот покажува и поделено време и вкупно време, најновиот круг на врвот
- Рестартирајте додека е паузирана; авто-спасува на timer-data.json за активности и излез

## Брзо започнете

Скачајте `PreciseTimer.exe` од [Releases](https://github.com/ZTOLH/precise-timer/releases) и двојно кликнете на него.
Изградете од извор користејќи го вграденото компилатор на Windows C # (не е потребен SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Извршете провери на однесувањето: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (отпечатува `ALL_CHECKS_PASSED`).

## Потреби

Windows 10 / 11 (32/64-bit) со.NET Framework 4.x (вклучен од Windows 10 1803).

## Ноти

- Датоте за лап се чуваат во `timer-data.json` покрај exe; избегнувајте папки само за читање како што е `C:\Program Files`.
- Часот не работи додека прозорецот е затворен; повторно отворање го враќа последниот протекъл час во пауза.

## Лицензии и кредити

[MIT](../../../LICENSE) © ZTOLH

---

За повеќе детали, снимки на екранот и целосна документација, видете [Пълно опростено кинеско читање](../../../README.md)

