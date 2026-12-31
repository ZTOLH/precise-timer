[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Тактоочу

Windows үчүн бир файлдык, портативдүү, нөлдүк көз карандысыз миллисекунддук секундомер. 11 KB exe эки жолу чыкылдатуу менен иштейт жана анын ичинде.NET Framework 4.x гана керек.

## Өзгөчөлүктөрү

- Милисекундалык дисплей (HH:MM:SS.mmm) Stopwatch / QueryPerformanceCounter менен иштейт, ар бир 8 мс жаңыланат
- Баштоо / Токтотуу / Убакытты жоготпостон кайра баштоо
- Айлампанын жазылышы, бөлүнгөн убакытты жана жалпы убакытты көрсөтөт, эң акыркы айлампа жогоруда
- тыныгууда кайра орнотуу; иш-аракеттер жана чыгуу боюнча timer-data.json автоматтык түрдө сактайт

## Тез баштагыла

`PreciseTimer.exe` жүктөп алыңыз [Releases](https://github.com/ZTOLH/precise-timer/releases) жана аны эки жолу чыкылдатыңыз.
Windows C# компиляторун колдонуу менен булактан түзүү (SDK талап кылынбайт):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Жүрүм-турум текшерүүлөрүн жүргүзүү: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED` басып чыгарат).

## Керектөөлөр

Windows 10 / 11 (32/64-бит) менен.NET Framework 4.x (Windows 10 1803-жылдан бери камтылган).

## Эскертүүлөр

- Lap маалыматтары `timer-data.json` файлында сакталат; `C:\Program Files` сыяктуу окуу үчүн гана папкалардан алыс болуңуз.
- Терезе жабык болсо, саат иштебейт; кайра ачуу токтоп турган абалдагы акыркы убакытты калыбына келтирет.

## Лицензия жана кредиттер

[MIT](../../../LICENSE) © ZTOLH

---

Көбүрөөк маалымат алуу үчүн, Скрайншоттор жана толук документтерди караңыз [Толук жөнөкөйлөтүлгөн кытайлык README](../../../README.md)

