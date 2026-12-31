[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Windows үчүн бир файлдуу, көчмө, нөлгө көз каранды миллисекунддук секундомер. 11 КБ exe эки жолу чыкылдатуу менен иштейт жана ага орнотулган.NET Framework 4.x гана керек.

## Өзгөчөлүктөрү

- Миллисекунддук дисплей (HH:MM:SS.mmm) секундомер / QueryPerformanceCounter менен иштейт, ар 8 мс жаңыланат
- Топтолгон убакытты жоготпостон баштоо / тыныгуу / улантуу
- Бөлүнгөн убакытты да, жалпы убакытты да көрсөтөт, эң жаңы айлампанын үстүндө
- Тыныгуу учурунда баштапкы абалга келтирүү; аракеттер жана чыгуулар боюнча timer-data.json'га автоматтык түрдө сактайт

## Тез баштагыла

`PreciseTimer.exe`ти [Releases](https://github.com/ZTOLH/precise-timer/releases) ичинен жүктөп алып, аны эки жолу чыкылдатыңыз.
Камтылган Windows C# компиляторунун жардамы менен булактан түзүңүз (SDK талап кылынбайт):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Жүрүм-турум текшерүүлөрүн жүргүзүү: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED` басып чыгарат).

## Керектөөлөр

Windows 10 / 11 (32/64-бит).NET Framework 4.x менен (Windows 10 1803 бери камтылган).

## Эскертүүлөр

- Lap маалыматтар exe жанында `timer-data.json` сакталат; `C:\Program Files` сыяктуу окуу үчүн гана папкалардан качыңыз.
- Терезе жабык турганда саат иштебейт; кайра ачуу акыркы өткөн убакытты тындырылган абалда калыбына келтирет.

## Лицензия жана кредиттер

[MIT](../../../LICENSE) © ZTOLH

---

Көбүрөөк маалымат алуу үчүн, Скрайншоттор жана толук документтерди караңыз [Толук жөнөкөйлөтүлгөн кытайлык README](../../../README.md)

