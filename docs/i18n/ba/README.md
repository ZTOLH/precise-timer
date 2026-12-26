[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Дөрөҫ ваҡыт

Windows өсөн бер файллы, күсермәле, нуль бәйлелек миллисекундлы тоҡомло сәғәт. 11 KB exe ике тапҡыр баҫып эшләй һәм бары тик.NET Framework 4.x-ҡа ғына кәрәк.

## Ҡалыптар

- Миллисекундлы дисплей (HH:MM:SS.mmm) Stopwatch / QueryPerformanceCounter менән тәьмин ителгән, һәр 8 мс яңыртҡан
- Башлау / Пауза / Артабанға күсеү ваҡытын юғалтмай
- Ярыш ваҡытын һәм дөйөм ваҡытты күрһәтеүсе ярыш яҙмаһы, иң яңы ярыш өҫкө өлөштә
- Паузала булған ваҡытта ҡабаттан ҡуйыу; автоматик рәүештә ваҡытлыса һаҡлана-data.json хәрәкәттәр һәм сығыу буйынса

## Тиҙҙән башлау

`PreciseTimer.exe` [Риллиздар](https://github.com/ZTOLH/precise-timer/releases) скачать һәм уны ике тапҡыр клик.
Сығанаҡтан Windows C# компиляторы менән төҙөү (бер SDK талап ителмәй):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Хәрәкәттең тәртибен тикшереүҙе башҡар: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED` баҫмалары).

## Талаптар

.NET Framework 4.x менән Windows 10 / 11 (32/64-бит) (Windows 10 1803 йылдан алып индерелгән).

## Иҫкәрмәләр

- Lap мәғлүмәттәре exe эргәһендә `timer-data.json` һаҡлана; `C:\Program Files` кеүек уҡырға ғына папкаларҙан ҡасығыҙ.
- Тәҙрә ябылған ваҡытта сәғәт эшләмәй; уны яңынан асыу һуңғы тапҡыр туҡтаған ваҡытты тергеҙә.

## Лицензия һәм кредит

[МИТ](../../../LICENSE) © ZTOLH

---

Тулыраҡ мәғлүмәт, скриншоттар һәм тулы документация өсөн [Төп ябайлаштырылған ҡытай уҡытыу](../../../README.md)

