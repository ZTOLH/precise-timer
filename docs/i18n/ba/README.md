[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Теүәл ваҡыты

Windows өсөн бер файллы, портатив, нуль-зависимость миллисекундлы хронометры. 11 КБ exe ике тапҡыр баҫып эшләй һәм тик.NET Framework 4.x программаһын ғына талап итә.

## Ҡалыптар

- Милисекундлы дисплей (HH:MM:SS.mmm) секундомер / QueryPerformanceCounter менән тәьмин ителгән, 8 мс һайын яңыртыла
- Башлау / Туҡтау / Теркәлгән ваҡытты юғалтмайынса яңынан башлау
- Тәүге әйләнеш ваҡыты һәм дөйөм ваҡыт күрһәтелгән, иң һуңғы әйләнеш өҫтә
- Туҡталғанда яңынан ҡуйыу; ғәмәлдә һәм сығыуҙа timer-data.json тип автоматик һаҡлана

## Тиҙҙән башлау

`PreciseTimer.exe` файлын [Releases](https://github.com/ZTOLH/precise-timer/releases) һылтанмаһынан йөкмәтегеҙ һәм ике тапҡыр төймәгә баҫығыҙ.
Windows C# компиляторы ярҙамында сығанаҡтан төҙөү (SDK талап ителмәй):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Тәртибе буйынса тикшереүҙәр үткәреү: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED` баҫтырып сығара).

## Талаптар

Windows 10 / 11 (32/64-бит) менән.NET Framework 4.x (Windows 10 1803 йылдан индерелгән).

## Иҫкәрмәләр

- Урау мәғлүмәт exe эргәһендә `timer-data.json`-та һаҡлана; `C:\Program Files` кеүек уҡыуға ғына тәғәйенләнгән папкаларҙан ҡасығыҙ.
- Тәҙрә ябылғанда сәғәт эшләмәй; яңынан асыу пауза хәлендә үткән һуңғы ваҡытты тергеҙә.

## Лицензия һәм кредит

[MIT](../../../LICENSE) © ZTOLH

---

Тулыраҡ мәғлүмәт, скриншоттар һәм тулы документация өсөн [Төп ябайлаштырылған ҡытай уҡытыу](../../../README.md)

