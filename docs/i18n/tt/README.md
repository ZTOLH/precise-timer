[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Windows өчен төгәл файл, портатив, нуль үзенә үзенә күрсәтмәккә булган миллисекунд таймер. 11 KB exe дәвамында үзенең җылындыруында һәм.NET Framework 4.x үзенә күрсәтмәккә булган.

## Функцияләр

- Миллисекунд күрсәте (HH:MM:SS.mmm) Stopwatch / QueryPerformanceCounter аркылы, 8 мс күрсәтәләр
- Башлану / Төшерү / Яңылтыу барлыгында күләмне үзенә саклай алган
- Лап күрсәте үзенең үзенә төшерелгән ва икенсе күрсәтәләр, яңылтылган күрсәте төшерелгән
- Төшерелгән күрсәтәләр булганда үзенең күрсәтелә, һәм үзенә күрсәтмәккә булган тәкъдим ителгән һәм чыгарылганда автоматик саклай

## Тиздән башлау

[Releases](https://github.com/ZTOLH/precise-timer/releases) аркылы `PreciseTimer.exe` лауын күчергә, һәм ул җылындыруында үзенең җылындыруында.
Бер нәфис Windows C# компиляторы аркылы (SDK-ны күрсәтмәгә) исәләтә:
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Төшенчәләрне үзенә күрсәтмәгә: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED` ны күрсәтә).

## Таләпләр

Windows 10 / 11 (32/64-бит).NET Framework 4.x (Windows 10 1803 аркылы күрсәтелгән).

## Искәрмәләр

- Лап мәгълүмәтләре exe янында `timer-data.json` дәвамында; `C:\Program Files` күрсәте һәм башка күрсәтмәләрне күрсәтмәгә.
- Күрсәте җылындыру үзенең күрсәте булганда; җылындыру үзенең күрсәте булганда үзенең күрсәтелә.

## Лицензия һәм кредитлар

[MIT](../../../LICENSE) © ZTOLH

---

Тулырак мәгълүмат, скриншотлар һәм тулы документлар өчен [Тулысынча гадиләштерелгән кытай теленнән укырга](../../../README.md)

