[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# تایمر دقیق

یک واحد فایل، قابل حمل، صفر وابستگی میلی ثانیه ای برای ویندوز. 11 KB exe با دو کلیک اجرا می شود و فقط به.NET Framework 4.x داخلی نیاز دارد.

## ځانګړتياوې

- نمایش میلی ثانیه ای (HH:MM:SS.mmm) با استفاده از Stopwatch / QueryPerformanceCounter ، هر 8 ms تجدید می شود
- شروع / توقف / ادامه بدون از دست دادن زمان جمع شده
- ضبط دور که هر دو زمان تقسیم و کل زمان را نشان می دهد، آخرین دور در بالا
- در حالی که متوقف شده است را دوباره تنظیم کنید؛ به طور خودکار به timer-data.json بر روی اقدامات و خروج ذخیره می شود

## چټک پېل

`PreciseTimer.exe` را از [Releases] ((https://github.com/ZTOLH/precise-timer/releases) دانلود کنید و دو بار روی آن کلیک کنید.
ساخت از منبع با استفاده از کامپایلر C# ویندوز داخلی (بدون SDK مورد نیاز):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
بررسی های رفتاری را اجرا کنید: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED` چاپ می کند).

## اړتياوې

ویندوز 10 / 11 (32/64 بیتی) با.NET Framework 4.x (از ویندوز 10 1803 شامل شده است).

## يادښتونه

- داده های لپ در `timer-data.json` در کنار exe ذخیره می شوند؛ از پوشه های فقط برای خواندن مانند `C:\Program Files` اجتناب کنید.
- وقتی پنجره بسته است ساعت کار نمی کند؛ باز کردن دوباره آخرین زمان گذرا را در حالت توقف بازیابی می کند.

## منښتليک او شکريه

[MIT](../../../LICENSE) © ZTOLH

---

د نورو معلوماتو لپاره، screenshots او بشپړ اسناد، وګورئ [بشپړ ساده چينايي README](../../../README.md)

