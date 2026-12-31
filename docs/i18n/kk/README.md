[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Нақты уақыт белгісі

Windows үшін бір файлды, портативті, нөлдік тәуелділіксіз миллисекундты секунды. 11 КБ exe қос шертумен жүреді және тек.NET Framework 4.x құрастырған қажет.

## Таңдау

- Милисекундтық дисплей (HH:MM:SS.mmm) Stopwatch / QueryPerformanceCounter-пен қамтамасыз етіледі, әрбір 8 мс жаңартылады
- Жинақталған уақытты жоғалтпай бастау / тоқтату / қайталау
- Айналма уақытын және жалпы уақытты, ең соңғы айналманы көрсететін айналма жазуы
- Тыныштықта қалпына келтіру; әрекеттер мен шығу кезінде timer-data.json автоматты түрде сақталады

## Тез бастау

`PreciseTimer.exe`-ді [Releases] ((https://github.com/ZTOLH/precise-timer/releases) дегеннен жүктеңіз және оны екі рет түртіңіз.
Windows C# компиляторын қолданып бастапқыдан құрастыру (SDK қажет емес):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Жүріс-тұрысты тексеру: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED` басып шығарады).

## Талаптар

Windows 10 / 11 (32/64 бит).NET Framework 4.x-пен (Windows 10 1803-тен бастап қосылған).

## Ескертулер

- Lap деректері `timer-data.json`-де exe-нің жанында сақталады; `C:\Program Files` сияқты тек оқу үшін арналған қапшықтардан аулақ болыңыз.
- Терезені жапқан кезде сағат жұмыс істемейді; қайта ашу соңғы үзілісте өткен уақытты қалпына келтіреді.

## Лицензия & кредиттер

[MIT](../../../LICENSE) © ZTOLH

---

Қосымша мәліметтер, скриншоттар және толық құжаттама үшін [Толық қарапайым қытай оқу](../../../README.md)

