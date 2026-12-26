[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Перакладны час

Адзін файлавы, портатыўны, нулявая залежнасць мілісекундны гадзінаў для Windows. 11 KB exe працуе на падвойнага клік і толькі патрабуе ўбудаванай.NET Framework 4.x.

## Асаблівасці

- Мілісекундны дысплей (HH:MM:SS.mmm) навакольны Stopwatch / QueryPerformanceCounter, абнаўляецца кожныя 8 мс
- Пачатак / Паза / Працяг без страты назапашанага часу
- Запіс круга, які паказвае як раздзяленне часу і агульны час, апошні круг на вяршыні
- Падставіць, калі пазіцыя; аўтаматычна захавае да timer-data.json на дзеянні і выхад

## Хутка пачаць

Загрузіце `PreciseTimer.exe` з [Releases](https://github.com/ZTOLH/precise-timer/releases) і падвойна націсніце яго.
Стварэнне з крыніцы з дапамогай убудаванага кампілятара Windows C # (без SDK не патрабуецца):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Выканайце паводзіны праверкі: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (выкладкі `ALL_CHECKS_PASSED`).

## Патрабаванні

Windows 10 / 11 (32/64-біт) з.NET Framework 4.x (уключаны з Windows 10 1803).

## Запісы

- Дадзеныя лапа захоўваюцца ў `timer-data.json` побач з exe; пазбягайце толькі чытальных тэкставых пап, такіх як `C:\Program Files`.
- Гадзіннік не працуе, калі акно зачынены; аднаўленне адновіць апошні час у пазіцыйным стане.

## Ліцэнзія & крэдыты

[MIT](../../../LICENSE) © ZTOLH

---

Для дадатковых падрабязнасцяў, скрыншотаў і поўнай дакументацыі, глядзіце [Поўны сціснуты кітайскі README](../../../README.md)

