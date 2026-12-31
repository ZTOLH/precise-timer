[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Вакыт төгәл

Windows өчен бер файллы, портатив, нуль бәйлелек миллисекундлы тоткарлау сәгать. 11 KB exe ике тапкыр басыгыз һәм бары тик встроенный.NET Framework 4.x кирәк.

## Функцияләр

- Миллисекундлы дисплей (HH:MM:SS.mmm) Stopwatch / QueryPerformanceCounter белән эшли, һәр 8 мс саен яңартыла
- Башлау / Тукталу / Бернинди дә вакыт югалтусыз дәвам итү
- Ярышны яздыру, икесе дә бүленгән вакыт һәм гомуми вакыт күрсәтү. Иң соңгы ярыш иң югарыда
- Тыныч вакытта яңадан кую; автомат рәвештә вакытлыча-мәгълүмат.jsonга хәрәкәтләр һәм чыгу турында саклый

## Тиздән башлау

`PreciseTimer.exe`ны [Releases](https://github.com/ZTOLH/precise-timer/releasesдан йөклә һәм ике тапкыр басыгыз.
Чыганактан төзекләндерү Windows C# компиляторы ярдәмендә (SDK кирәкми):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Хакыйкатьне тикшерү: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED`)

## Таләпләр

.NET Framework 4.x белән Windows 10 / 11 (32/64 бит) (Windows 10 1803 елдан индерелгән).

## Искәрмәләр

- Lap мәгълүматлары exe янында `timer-data.json`да саклана; `C:\Program Files` кебек укырга гына мөмкин булган папкалардан сакланырга кирәк.
- Тәрезә ябылганда сәгать эшләми; аны яңадан ачып, соңгы вакыт тукталган хәлдә кайта.

## Лицензия һәм кредитлар

[MIT](../../../LICENSE) © ZTOLH

---

Тулырак мәгълүмат, скриншотлар һәм тулы документлар өчен [Тулысынча гадиләштерелгән кытай теленнән укырга](../../../README.md)

