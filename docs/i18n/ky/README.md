[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Так убакыт

Windows үчүн бир файлдуу, көчүрмөктүү, нөлдүк көз карандылыктуу миллисекунддук токтоо саат. 11 KB exe эки чыкылдатуу менен иштейт жана.NET Framework 4.x гана керек.

## Өзгөчөлүктөрү

- Миллисекунддук дисплей (HH:MM:SS.mmm) Stopwatch / QueryPerformanceCounter менен иштейт, ар 8 мс жаңыланды
- Баштоо / Туруктуулук / Убактылуу токтотуу
- Толук убакыт жана бөлүнүү убактысын көрсөткөн айлампанын жазуусу, эң жаңы айлампа жогоруда
- Токтогондо кайра орнотуу; иш-аракеттер жана чыгуу боюнча timer-data.json автоунаа сакталат

## Тез баштагыла

`PreciseTimer.exe` [Releases](https://github.com/ZTOLH/precise-timer/releases) дегенди жүктөп, эки жолу чыкылдатыңыз.
Windows C# компиляторунун иштөөсүн колдонуу менен булактан түзүү (SDK талап кылынбайт):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Жүрүм-туруму текшерилген: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED` басып чыгарылат).

## Керектөөлөр

.NET Framework 4.x менен Windows 10 / 11 (32/64-бит) (Windows 10 1803-жылдан бери камтылган).

## Эскертүүлөр

- Lap маалыматтар exe жанында `timer-data.json` сакталат; `C:\Program Files` сыяктуу окууга гана арналган папкаларды этибарга алыңыз.
- Терезени жапкан учурда саат иштебейт; кайра ачылганда акыркы убакытты токтотулган абалда калыбына келтирет.

## Лицензия жана кредиттер

[МИТ](../../../LICENSE) © ZTOLH

---

Көбүрөөк маалымат алуу үчүн, Скрайншоттор жана толук документтерди караңыз [Толук жөнөкөйлөтүлгөн кытайлык README](../../../README.md)

