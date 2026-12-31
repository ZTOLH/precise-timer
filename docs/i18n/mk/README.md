[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Еднофилт, портабилен, без зависности милисекунден таймер за Windows. Извршува се во 11 KB exe и се започнува со двојно кликнување, а само за извршувањето на вградениот.NET Framework 4.x.

## Карактеристики

- Извршува се милисекундни показатели (HH:MM:SS.mmm) преку Stopwatch / QueryPerformanceCounter, обновува се секој 8 милисекунди
- Започнување / паузирање / продолжување без загуба на накопираното време
- Записување на лапови со појавување на сепарираниот временски период и целото време, новиот лап на врх
- Поново наредување во паузата; автоматски се снимува во timer-data.json при дейност и при излез

## Брзо започнете

Скарни `PreciseTimer.exe` од [Релизите](https://github.com/ZTOLH/precise-timer/releases) и двојно кликни го.
Изгради од изворни код преку вграденото C# компилатор на Windows (без потреба за SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Изврши проверки на поведението: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (из печати `ALL_CHECKS_PASSED`).

## Потреби

Windows 10 / 11 (32/64 бита) со.NET Framework 4.x (вклучено од Windows 10 1803).

## Ноти

- Податоците за лапови се снимуваат во `timer-data.json` до извршувањето на exe; избегнувајте читални фолдери како `C:\Program Files`.
- Часот не работи кога прозорецот е затворен; отворање повторно врати последното прошло време во состојба на пауза.

## Лицензии и кредити

[MIT](../../../LICENSE) © ZTOLH

---

За повеќе детали, снимки на екранот и целосна документација, видете [Пълно опростено кинеско читање](../../../README.md)

