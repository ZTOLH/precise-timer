[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · **Русский** · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer — миллисекундный таймер

Однофайловый портативный секундомер для Windows без зависимостей. Исполняемый файл размером 11 КБ запускается двойным щелчком и требует только встроенный .NET Framework 4.x.

## Ключевые возможности

- Отображение миллисекунд (HH:MM:SS.mmm) на базе Stopwatch / QueryPerformanceCounter, обновление каждые 8 мс
- Старт / Пауза / Продолжение без потери накопленного времени
- Круги с отображением как интервала, так и общего времени; последний круг сверху
- Сброс на паузе; автоматическое сохранение в timer-data.json при действиях и закрытии

## Быстрый старт

Скачайте `PreciseTimer.exe` из [Releases](https://github.com/ZTOLH/precise-timer/releases) и запустите двойным щелчком.
Сборка из исходников встроенным компилятором C# Windows (SDK не нужен):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Проверка поведения: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (вывод `ALL_CHECKS_PASSED`).

## Требования

Windows 10 / 11 (32/64 разряда) с .NET Framework 4.x (встроен начиная с Windows 10 1803).

## Примечания

- Данные сохраняются в `timer-data.json` рядом с exe; избегайте папок без прав записи, например `C:\Program Files`.
- При закрытом окне время не идёт; при повторном открытии состояние восстанавливается на паузе.

## Лицензия и авторство

[MIT](../../../LICENSE) © ZTOLH

---

Полные детали, скриншоты и технические заметки см. в [Полная документация на китайском](../../../README.md)
