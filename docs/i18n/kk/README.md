[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Windows жүйесіне арналған бір файлды, портативті, нөлге тәуелді миллисекундтық секундомер. 11 Кбайт exe екі рет басу арқылы іске қосылады және тек кірістірілген.NET Framework 4.x қажет.

## Таңдау

- Миллисекундтық дисплей (СС:АА:СС.мм) секундомер/QueryPerformanceCounter арқылы жұмыс істейді, әр 8 мс сайын жаңартылады
- Жинақталған уақытты жоғалтпай бастау / кідірту / жалғастыру
- Бөлінген уақытты да, жалпы уақытты да көрсететін айналым жазуы, жоғарғы жағындағы ең жаңа айналым
- Кідірту кезінде қалпына келтіру; әрекеттер мен шығу кезінде timer-data.json файлына автоматты түрде сақтайды

## Тез бастау

[Releases](https://github.com/ZTOLH/precise-timer/releases) ішінен `PreciseTimer.exe` жүктеп алып, оны екі рет басыңыз.
Кірістірілген Windows C# компиляторын пайдаланып көзден құрастырыңыз (SDK қажет емес):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Мінез-құлық тексерулерін іске қосыңыз: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED` басып шығарады).

## Талаптар

.NET Framework 4.x жүйесі бар Windows 10/11 (32/64 бит) (Windows 10 1803 жүйесінен бастап кіреді).

## Ескертулер

- Lap деректері exe жанында `timer-data.json` ішінде сақталады; `C:\Program Files` сияқты тек оқуға арналған қалталардан аулақ болыңыз.
- Терезе жабылған кезде сағат жұмыс істемейді; қайта ашу соңғы өткен уақытты кідіртілген күйде қалпына келтіреді.

## Лицензия & кредиттер

[MIT](../../../LICENSE) © ZTOLH

---

Қосымша мәліметтер, скриншоттар және толық құжаттама үшін [Толық қарапайым қытай оқу](../../../README.md)

