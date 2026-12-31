[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Windows үшін бір файлды, жылдам, басқа қатарлардан тәуелсіз миллисекунд тайм-көрсеткіш. 11 KB exe файлын екі жағынан басқау арқылы жұмыс істейді және 4.x негізгі.NET Framework-ті қажет етеді.

## Таңдау

- Миллисекунд көрсеткіші (HH:MM:SS.mmm) Stopwatch / QueryPerformanceCounter арқылы ұйымдастырылған, 8 мс-те қайта жаңартылады
- Бастау / жалғастыру / жалғастыру барысында жиналған уақыт үлкен болмайды
- Лап жазылуы бірінші үшін тайм-бөлігі мен барлық уақытын көрсетеді, жаңа лап төменде
- Жалғастырылғанда қайта құру; әрекеттер және шығу кезінде автоматты түрде timer-data.json-ге сақталады

## Тез бастау

[Басқару](https://github.com/ZTOLH/precise-timer/releases) бөлімін қайталау үшін `PreciseTimer.exe`-ді жүктеңіз және оны екі жағынан басқаңыз.
Құрылымды қолданысқа арналған Windows C# компиляторы (SDK-ны қажет етпейді) арқылы құрылымды жасаңыз:
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Құрылымды тексеру: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED`-ді шығарады).

## Талаптар

Windows 10 / 11 (32/64-бит).NET Framework 4.x (Windows 10 1803-ден бастап енгізілген).

## Ескертулер

- Лап деректері exe файлының жағында `timer-data.json`-де сақталады; `C:\Program Files`-тәрізді тұрақты қатарлардан алынбайды.
- Желім басқа болмауында сақталады; қайта ашылғанда жалғастырылған тұрақты уақыт қайта ашылады.

## Лицензия & кредиттер

[MIT](../../../LICENSE) © ZTOLH

---

Қосымша мәліметтер, скриншоттар және толық құжаттама үшін [Толық қарапайым қытай оқу](../../../README.md)

