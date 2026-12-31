[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Сониясанҷи ягонаи файл, сайёр, аз вобастагии сифр сониясанҷ барои Windows. exe 11 KB бо пахши дукарата кор мекунад ва танҳо ба.NET Framework 4.x дарунсохт ниёз дорад.

## Хусусиятҳо

- Намоиши миллисония (HH: MM: SS.mmm) аз ҷониби Сониясанҷ / QueryPerformanceCounter, ҳар 8 мс нав карда мешавад
- Оғоз / Таваққуф / Идома бидуни талафи вақти ҷамъшуда
- Сабти давр ҳам вақти тақсим ва ҳам вақти умумиро нишон медиҳад, даври навтарин дар боло
- Ҳангоми таваққуф аз нав барқарор кардан; дар бораи амалҳо ва баромадан ба timer-data.json худкор захира мекунад

## Оғози зуд

`PreciseTimer.exe`-ро аз [Releases](https://github.com/ZTOLH/precise-timer/releases) зеркашӣ кунед ва онро ду маротиба клик кунед.
Бо истифода аз компилятори дарунсохташудаи Windows C# аз манбаъ созед (не SDK лозим нест):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Санҷишҳои рафториро иҷро кунед: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED`-ро чоп мекунад).

## Талаботҳо

Windows 10 / 11 (32/64-бит) бо.NET Framework 4.x (аз Windows 10 1803 дохил карда шудааст).

## Номҳо

- Маълумоти даврӣ дар `timer-data.json` дар паҳлӯи exe нигоҳ дошта мешавад; аз ҷузвдонҳои танҳо барои хондан худдорӣ кунед, ба монанди `C:\Program Files`.
- Ҳангоми пӯшидани тиреза соат кор намекунад; аз нав кушодан вақти гузаштаро дар ҳолати таваққуф барқарор мекунад.

## Иҷозатнома ва қарзҳо

[MIT](../../../LICENSE) © ZTOLH

---

Барои маълумоти бештар, скриншотҳо ва ҳуҷҷатҳои пурра дар [README пурраи забони чинӣ](../../../README.md)

