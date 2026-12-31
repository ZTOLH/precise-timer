[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Бир-файл, портативтиг, 0-депенденция миллисекунд секунда стопкниги Windows дээш. 11 KB exe ийи катап чүктедир болгаш даштыкы.NET Framework 4.x-тен эвээш херек.

## Функциялар

- Миллисекундтуң көргүзүү (HH:MM:SS.mmm) хронометр / QueryPerformanceCounter-биле, 8 мсекинде чаартылган
- Баштапкы / Чадаанчы / Кайыыр үени уттуп чокка уламчылаар
- Чагырыктың чурумун көргүзүп турар, даштыкы болгаш ниити үени көргүскен, эң дүрген чартыктарны дээжинде
- Чадаашкын үезинде салгалдарын; автоматтыг-сактап timer-data.json дээрде ажылдарны кылып, доозуп эгелээр

## Шынжыры-биле эгелей бээр

`PreciseTimer.exe`-ни [Releases](https://github.com/ZTOLH/precise-timer/releases)ден үнүп алгаш, ийи катап каастаар.
Сүрезиннерден тургузуп алырда, Windows C# компиляторуну ажыглап болур (SDK-ны ажыглаары чугула):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
РФ су-биле харылзаасы бар: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` Звенигород (З `ALL_CHECKS_PASSED` венигорд).

## Негелделер

2014 чылдың август 3-те Windows 8.1 (32/64-бит) база.NET Framework 4.x (Windows 10 1809-тен бээр кирген).

## _Чаа

- 1980 чылдан тура, ол «Спу `timer-data.json` тник» деп атты алган; ооң соонда «Союз-2.1б», а оон соңгаар «Сою `C:\Program Files` ́з-3.1».
- Күнү-чада даштыкы терезени ажыткан үеде чоруп турар эвес; катап ажыткаш, соңгу удаага чедир эрткен үени сагып алыр.

## Лицензия

[MIT](../../../LICENSE) © ZTOLH

---

Болгаан медээлерни, скриншоттарны болгаш кежигүннерни көрүңерем: [Чаңгыс-даа ажык эвес уннар бар.](../../../README.md)

