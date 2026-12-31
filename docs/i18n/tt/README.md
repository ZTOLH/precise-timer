[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Төгәл вакыт

Windows өчен бер файллы, портатив, нульле-зависимость миллисекундлы хронометры. 11 КБ exe ике тапкыр басу белән эшли һәм.NET Framework 4.x төзергә генә кирәк.

## Функцияләр

- Милисекундлы дисплей (HH:MM:SS.mmm) Stopwatch / QueryPerformanceCounter белән эшли, 8 мс саен яңартыла
- Башлау / Туктату / Җыелган вакытны югалтмыйча дәвам итү
- Бер әйләнешнең яздырылуы: вакытның аермасы һәм гомуми вакыт, иң соңгы әйләнеш
- Туктатып торганда яңадан кую; гамәлләр һәм чыгу вакытында автомат рәвештә timer-data.json итеп саклый

## Тиздән башлау

`PreciseTimer.exe`-ны [Releases] (((https://github.com/ZTOLH/precise-timer/releases) битеннән йөкләгез һәм аңа ике тапкыр басыгыз.
Windows C# компиляторын кулланып чыганактан төзергә (SDK кирәкми):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Тәртипне тикшерү: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED`)

## Таләпләр

Windows 10 / 11 (32/64-бит) белән.NET Framework 4.x (Windows 10 1803 елдан кертелгән).

## Искәрмәләр

- Узыш мәгълүматлары exe янында `timer-data.json`да саклана; `C:\Program Files` кебек бары уку өчен папкалардан качыгыз.
- Тәрәзә ябылган вакытта сәгать эшләми; яңадан ачу пауза хәлендә узган соңгы вакытны кире кайтара.

## Лицензия һәм кредитлар

[MIT](../../../LICENSE) © ZTOLH

---

Тулырак мәгълүмат, скриншотлар һәм тулы документлар өчен [Тулысынча гадиләштерелгән кытай теленнән укырга](../../../README.md)

