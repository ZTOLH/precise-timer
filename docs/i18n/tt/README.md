[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Windows өчен бер файллы, портатив, нульгә бәйле миллисекунд секундомер. 11 КБ экс ике тапкыр чирттереп эшли һәм урнаштырылган.NET Framework 4.x.

## Функцияләр

- Миллисекунд дисплей (HH: MM: SS.mmm) Stopwatch / QueryPerformanceCounter белән эшләнгән, һәр 8 мс яңартыла.
- Startыелган вакытны югалтмыйча башлау / пауза / дәвам итү
- Аерылган вакытны да, гомуми вакытны да күрсәтүче лап язу, өстендә иң яңа әйләнеш
- Пауза вакытында торгызу; таймер-data.json гамәлләр һәм чыгу турында автоматик рәвештә саклый

## Тиздән башлау

`PreciseTimer.exe`-ны [Releases] (https://github.com/ZTOLH/precise-timer/releases) -тан күчереп алыгыз һәм икеләтә басыгыз.
Эчке Windows C # компилярын кулланып чыганактан төзегез (SDK кирәк түгел):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Тәртип тикшерүләрен эшләгез: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED` бастыра).

## Таләпләр

Windows 10/11 (32/64-бит).NET Framework 4.x белән (Windows 10 1803 елдан кертелгән).

## Искәрмәләр

- Лап мәгълүматлары `timer-data.json`да exe янында саклана; `C:\Program Files` кебек укылган папкалардан сакланыгыз.
- Тәрәзә ябылган вакытта сәгать эшләми; яңадан ачылу паузаланган хәлдә соңгы вакытны торгыза.

## Лицензия һәм кредитлар

[MIT] (LICENSE) © ZTOLH

---

Тулырак мәгълүмат, скриншотлар һәм тулы документлар өчен [Тулысынча гадиләштерелгән кытай теленнән укырга](../../../README.md)

