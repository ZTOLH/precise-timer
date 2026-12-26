[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Дұрыс уақыт

Windows үшін бір файл, портативті, нөлдік миллисекундтық тоқтату сағаты. 11 KB exe екі басу арқылы жүреді және тек.NET Framework 4.x-ті қажет етеді.

## Таңдау

- Миллисекундтық дисплей (HH:MM:SS.mmm) Stopwatch / QueryPerformanceCounter-мен қамтамасыз етіледі, 8 мс сайын жаңартылады
- Бастау / Тоқтап тұру / Қайталау жинақталған уақытты жоғалтпай
- Облыс айлағының түсірімі, толық және бөлінген уақыт
- Паузада қайта орнату; автоматты түрде timer-data.json-ға әрекет және шығу туралы сақталады

## Тез бастау

`PreciseTimer.exe` [Releases](https://github.com/ZTOLH/precise-timer/releases) дегеннен жүктеңіз және оны екі рет басу.
Windows C# компиляторын (SDK қажет емес) қолдана отырып, қайдан құру:
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Жүріс-тұрысы тексерілсін: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED` басып шығару).

## Талаптар

.NET Framework 4.x (Windows 10 1803 жылдан бері қосылған) бар Windows 10 / 11 (32/64-бит).

## Ескертулер

- Lap деректер exe-нің жанында `timer-data.json`-де сақталады; `C:\Program Files` сияқты тек оқуды құрайтын қапшықтардан аулақ болу керек.
- Терезенің жабылуы кезінде сағат жұмыс істемейді; қайта ашу соңғы уақытқа тоқтаған күйде қалпына келтіреді.

## Лицензия & кредиттер

[MIT](../../../LICENSE) © ZTOLH

---

Қосымша мәліметтер, скриншоттар және толық құжаттама үшін [Толық қарапайым қытай оқу](../../../README.md)

