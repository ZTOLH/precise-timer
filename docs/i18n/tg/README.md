[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Вақти дақиқ

Як файли ягона, портативӣ, миллисекундӣ барои Windows. 11 KB exe бо дучанд клик кор мекунад ва танҳо ба.NET Framework 4.x воридшуда ниёз дорад.

## Хусусиятҳо

- Нишондиҳандаи миллисекундӣ (HH: MM: SS.mmm) бо дастгоҳи Stopwatch / QueryPerformanceCounter таъмин карда мешавад, ҳар 8ms навсозӣ карда мешавад
- Оғоз / Танаффус / Барқароркунӣ бе талафоти вақти ҷамъшуда
- Сабти давр, ки ҳам вақти тақсимшуда ва ҳам вақтро нишон медиҳад, даври навтарин дар боло
- Ҳангоми таваққуфкунӣ аз нав танзим кунед; ба таври худкор дар timer-data.json ҳангоми амал ва баромадан захира мекунад

## Оғози зуд

`PreciseTimer.exe`-ро аз [Releases] ((https://github.com/ZTOLH/precise-timer/releases) зеркашӣ кунед ва онро ду маротиба клик кунед.
Бо истифода аз компилятори Windows C # сохташуда аз сарчашма сохтан (бе зарурати SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Санҷишҳои рафториро иҷро кунед: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED`-ро чоп мекунад).

## Талаботҳо

Windows 10 / 11 (32/64-bit) бо.NET Framework 4.x (аз Windows 10 1803 дохил карда шудааст).

## Номҳо

- Маълумоти давр дар `timer-data.json` дар паҳлӯи exe нигоҳ дошта мешавад; аз папкаҳои танҳо барои хондан ба монанди `C:\Program Files` худдорӣ кунед.
- Вақте ки тиреза пӯшида аст, соат кор намекунад; бозкушодани он охирин вақти гузаштаро дар ҳолати таваққуф барқарор мекунад.

## Иҷозатнома ва қарзҳо

[MIT](../../../LICENSE) © ZTOLH

---

Барои маълумоти бештар, скриншотҳо ва ҳуҷҷатҳои пурра дар [README пурраи забони чинӣ](../../../README.md)

