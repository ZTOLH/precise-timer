[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Портатыўны, адзін-файловы, беззаўважаны мілісекундны таймер для Windows. Экэў 11 кб працуе пад дабрым клікаваннем і толькі патрэбна внутраны.NET Framework 4.x.

## Асаблівасці

- Дысплеі мілісекундаў (HH:MM:SS.mmm), выкарыстоўвае Stopwatch / QueryPerformanceCounter, апрацоўваецца кожныя 8 мілісекундаў
- Пачатак / Паўтаванне / Паверхніца без утраты засумляванага часу
- Адзінка лапаў, якая паказвае і час падзялы, і загальны час, найноўейшы лап на верхнім роўні
- Сцігненне падчас паўтавання; аўтасахаванне ў файле timer-data.json пад час дзеянняў і выхаду

## Хутка пачаць

Скарыстайце `PreciseTimer.exe` з [Рэлізах](https://github.com/ZTOLH/precise-timer/releases) і клікніце яго двойным клікаваннем.
Кампільюйце з дыялкі выкарыстоўваючы внутраны C#-компілятар Windows (не патрэбна SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Выканайце размовныя тэсты: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (выводзіць `ALL_CHECKS_PASSED`).

## Патрабаванні

Windows 10 / 11 (32/64-рыт) з.NET Framework 4.x (уключаецца з Windows 10 1803).

## Запісы

- Дадзеныя лапаў зберажаны ў `timer-data.json` разам з экэў; убачыць папкі, якія маюць статус "толькі для чытання", такія як `C:\Program Files`.
- Калі віднае працягваецца, калі віднае закрыта; перазапусканне восстанавляе папярэдні час выкарыстання ў стане паўтавання.

## Ліцэнзія & крэдыты

[MIT](../../../LICENSE) © ZTOLH

---

Для дадатковых падрабязнасцяў, скрыншотаў і поўнай дакументацыі, глядзіце [Поўны сціснуты кітайскі README](../../../README.md)

