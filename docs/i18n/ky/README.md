[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Windowsда жүрүүчү, бир файлдын, үзөнөтүүсүз, миллисекундларга байланыштырмалы саатчы. 11 KB exe файлын жооп үчүн төмөнкү үзүнөтүү керак,.NET Framework 4.x үзөнөтүүсү үчүн.

## Өзгөчөлүктөрү

- Миллисекундларды көрсөтүү (HH:MM:SS.mmm) Stopwatch / QueryPerformanceCounter ынтымдагы, 8 мс-да жаңылатат.
- Башланыш / төмөнкүлөш / яңылыш үчүн көтөрүлгөн ууу үчүн бирге үзөнөтүүсүз.
- Лап күчүнүн күчүнүн үзүнөтүүсү, бул таралып үзүнөтүүсү жана бардык ууу үчүн, иң жаңы лап үстүнде.
- Төмөнкүлөштөрдө үзөнөтүүсүн күчүнүн үзүнөтүүсү; эрежелерге жана чыгып чыгып үзүнөтүүсүн үзүнөтүүсүн үзүнөтүүсүн үзүнөтүүсү.

## Тез баштагыла

[Releases](https://github.com/ZTOLH/precise-timer/releases) аркылуу `PreciseTimer.exe` түгелдәге жооп үчүн.
Биринчи Windows C# компилятору аркылуу үзүнөтүүсү (SDK-ны керак эмесь):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Таралып үзүнөтүүдү ынтымдагы: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED` жазылат).

## Керектөөлөр

Windows 10 / 11 (32/64-бит).NET Framework 4.x (Windows 10 1803-ден баштап күчөнөтүүсү).

## Эскертүүлөр

- Лап мәлүмтәләри `timer-data.json` үзүнөтүүсүн үзүнөтүүсүнде; `C:\Program Files` жана башка төмөнкүлөш үзүнөтүүсүн күчөнөтүүсү.
- Күчөнөтүү үзүнөтүүсүнде жылын үзүнөтүүсү; үзүнөтүүсүн үзүнөтүүсүн үзүнөтүүсүн үзүнөтүүсү.

## Лицензия жана кредиттер

[MIT](../../../LICENSE) © ZTOLH

---

Көбүрөөк маалымат алуу үчүн, Скрайншоттор жана толук документтерди караңыз [Толук жөнөкөйлөтүлгөн кытайлык README](../../../README.md)

