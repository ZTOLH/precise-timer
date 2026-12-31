[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Аднафайлавы, партатыўны, мілісекундны секундамер без залежнасці для Windows. 11 КБ exe запускаецца пры падвойным пстрычцы і патрабуе толькі ўбудаванай.NET Framework 4.x.

## Асаблівасці

- Дысплей у мілісекундах (HH:MM:SS.mmm) на аснове секундамера / QueryPerformanceCounter, абнаўляецца кожныя 8 мс
- Пачатак / прыпыненне / аднаўленне без страты назапашанага часу
- Запіс круга паказвае як прамежкавы час, так і агульны час, апошні круг зверху
- Скінуць падчас паўзы; аўтаматычнае захаванне ў timer-data.json пры выкананні дзеянняў і выхадзе

## Хутка пачаць

Спампуйце `PreciseTimer.exe` з [Releases](https://github.com/ZTOLH/precise-timer/releases) і двойчы пстрыкніце па ім.
Зборка з зыходнага кода з дапамогай убудаванага ў Windows кампілятара C# (SDK не патрабуецца):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Запусціце паводніцкія праверкі: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (друкуе `ALL_CHECKS_PASSED`).

## Патрабаванні

Windows 10 / 11 (32/64-біт) з.NET Framework 4.x (уключана з Windows 10 1803).

## Запісы

- Даныя круга захоўваюцца ў `timer-data.json` побач з exe; пазбягайце даступных толькі для чытання тэчак, такіх як `C:\Program Files`.
- Гадзіннік не працуе, калі акно зачынена; паўторнае адкрыццё аднаўляе апошні мінулы час у стане паўзы.

## Ліцэнзія & крэдыты

[MIT](../../../LICENSE) © ZTOLH

---

Для дадатковых падрабязнасцяў, скрыншотаў і поўнай дакументацыі, глядзіце [Поўны сціснуты кітайскі README](../../../README.md)

