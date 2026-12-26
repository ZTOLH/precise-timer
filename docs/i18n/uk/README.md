[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Одnofайловий портативний мілісекундний секундомір без залежностей для Windows. Виконуваний файл розміром 11 KB запускається подвійним кліком і потребує лише вбудованого .NET Framework 4.x.

## Ключові можливості

- Відображення мілісекунд (HH:MM:SS.mmm) на основі Stopwatch / QueryPerformanceCounter, оновлення кожні 8 мс
- Старт / Пауза / Продовження без втрати накопиченого часу
- Запис кіл із часом кола та загальним часом, найновіше коло зверху
- Скидання під час паузи; автоматичне збереження до timer-data.json при діях і закритті

## Швидкий старт

Завантажте `PreciseTimer.exe` із [Releases](https://github.com/ZTOLH/precise-timer/releases) і двічі клацніть його.
Зберіть із джерел за допомогою вбудованого C#-компілятора Windows (SDK не потрібен):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Запустіть перевірку поведінки: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (виводить `ALL_CHECKS_PASSED`).

## Системні вимоги

Windows 10 / 11 (32/64-bit) із .NET Framework 4.x (вбудовано починаючи з Windows 10 1803).

## Примітки

- Дані кіл зберігаються у `timer-data.json` поруч із exe; уникайте каталогів лише для читання, напр. `C:\Program Files`.
- Годинник не йде, поки вікно закрито; при повторному відкритті відновлюється останній минулий час у стані паузи.

## Ліцензія та авторство

[MIT](../../../LICENSE) © ZTOLH

---

Усі деталі, скріншоти та технічні примітки див. у [Повна документація китайською](../../../README.md)

