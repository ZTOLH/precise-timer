[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Давраи дақиқ

Соати як файл, портативӣ ва муттаҳидшавии нуфуз барои Windows. 11 KB exe бо клик дучанд идома медиҳад ва танҳо ба.NET Framework 4.x дохил карда мешавад.

## Хусусиятҳо

- Дисплейи миллисекунди (HH:MM:SS.mmm) бо қувваи Stopwatch / QueryPerformanceCounter, ҳар 8 мс нав карда мешавад
- Оғоз / Пауза / Идома бе талафоти вақти ҷамъшуда
- Тасвири даври нишон медиҳад, ки ҳам вақти тақсим ва ҳам вақти умумии, навтарин давра дар боло
- Ҳангоми қатъият барқарор кунед; ба timer-data.json дар амалҳо ва баромадан ҳифз мекунад

## Оғози зуд

`PreciseTimer.exe`-ро аз [Releases](https://github.com/ZTOLH/precise-timer/releases зеркашӣ кунед ва онро ду маротиба клик кунед.
Аз манбаъ бо истифода аз компилятори C #-и дохилшуда Windows (намебояд SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Санҷиши рафториро иҷро кунед: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (затифҳои `ALL_CHECKS_PASSED`).

## Талаботҳо

Windows 10 / 11 (32/64-бит) бо.NET Framework 4.x (аз Windows 10 1803 дохил карда шудааст).

## Номҳо

- Маълумоти Lap дар `timer-data.json` дар канори exe нигоҳ дошта мешавад; аз папкаҳои танҳо хондашаванда, ба монанди `C:\Program Files` дурӣ ҷӯед.
- Ҳангоми бастани тиреза соат кор намекунад; боз кушодан вақти охиринро дар ҳолати қатъӣ барқарор мекунад.

## Иҷозатнома ва қарзҳо

[MIT](../../../LICENSE) © ZTOLH

---

Барои маълумоти бештар, скриншотҳо ва ҳуҷҷатҳои пурра дар [README пурраи забони чинӣ](../../../README.md)

