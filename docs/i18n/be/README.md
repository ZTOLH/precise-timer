[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Дакладны Таймер

Адзін-файл, партатыўны, нуль-залежнасці мілісекундны стоп-гадзіннік для Windows. 11 КБ exe працуе на двайны клік і толькі мае патрэбу ў убудаванай.NET Framework 4.x.

## Асаблівасці

- Мілісекундны дысплей (HH:MM:SS.mmm) з дапамогай Stopwatch / QueryPerformanceCounter, абнаўляецца кожныя 8 мс
- Пачатак / паўза / аднаўленне без страты назапашанага часу
- Запіс круга, які паказвае як час раздзялення, так і агульны час, самы новы круг зверху
- Аднавіць пры паўзе; аўтаматычна захоўвае да timer-data.json на дзеянні і выхаду

## Хутка пачаць

Загрузіце `PreciseTimer.exe` з [Releases] (((https://github.com/ZTOLH/precise-timer/releases) і два разы націсніце яго.
Стварэнне з першаснага кода з дапамогай убудаванага кампілятара Windows C # (без неабходнасці SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Правядзіце праверкі паводзін: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (друкуе `ALL_CHECKS_PASSED`).

## Патрабаванні

Windows 10 / 11 (32/64-біт) з.NET Framework 4.x (уключаны з Windows 10 1803).

## Запісы

- Дадзеныя прабегу захоўваюцца ў `timer-data.json` побач з exe; пазбягайце тэчак толькі для чытання, такіх як `C:\Program Files`.
- Гадзіннік не працуе, калі акно зачынена; паўторнае адкрыццё аднаўляе апошні прайшоў час у стане паўзы.

## Ліцэнзія & крэдыты

[MIT](../../../LICENSE) © ZTOLH

---

Для дадатковых падрабязнасцяў, скрыншотаў і поўнай дакументацыі, глядзіце [Поўны сціснуты кітайскі README](../../../README.md)

