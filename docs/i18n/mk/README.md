[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Прецизен тајмер

Едно-файл, пренослив, нула зависност милисекунден стоп часовник за Windows.

## Карактеристики

- Милисекунден дисплеј (HH: MM: SS.mmm) снабден со стоп часовник / QueryPerformanceCounter, обновува се на секои 8 ms
- Почеток / пауза / продолжување без губење на акумулирано време
- Запис на кругот покажува и поделено време и вкупно време, најново коло на врвот
- Ресетира додека е паузирано; автоматски зачувува на timer-data.json на акции и излез

## Брзо започнете

Преземете го `PreciseTimer.exe` од [Releases] (((https://github.com/ZTOLH/precise-timer/releases) и двократно кликнете на него.
Изградете од изворот со користење на вградениот Windows C # компилатор (не е потребен SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Поставување на проверки на однесувањето: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (издава `ALL_CHECKS_PASSED`).

## Потреби

Windows 10 / 11 (32/64-битни) со.NET Framework 4.x (вклучен од Windows 10 1803).

## Ноти

- Податоците за лап се складираат во `timer-data.json` покрај exe; избегнувајте папки само за читање како што е `C:\Program Files`.
- Часовникот не работи додека прозорецот е затворен; повторно отворање го враќа последното поминато време во пауза.

## Лицензии и кредити

[MIT]{\ LICENSE} © ЗТОЛХ

---

За повеќе детали, снимки на екранот и целосна документација, видете [Пълно опростено кинеско читање](../../../README.md)

