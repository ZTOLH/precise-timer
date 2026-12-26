[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer — کرونومتر دقیق میلی‌ثانیه‌ای

کرونومتر میلی‌ثانیه‌ای تک‌فایلی، قابل حمل و بدون وابستگی برای ویندوز. فایل exe به اندازه 11 KB با دو بار کلیک اجرا می‌شود و تنها به .NET Framework 4.x تعبیه‌شده در سیستم نیاز دارد.

## ویژگی‌های اصلی

- نمایش میلی‌ثانیه (HH:MM:SS.mmm) مبتنی بر Stopwatch / QueryPerformanceCounter، به‌روزرسانی هر 8 ms
- شروع / توقف موقت / ادامه بدون از دست رفتن زمان انباشته
- ثبت دوره، زمان segment و زمان کل را هم‌زمان نشان می‌دهد، جدیدترین دوره در بالا
- بازنشانی در حالت توقف موقت؛ ذخیره خودکار در timer-data.json هنگام عملیات و بسته شدن

## شروع سریع

`PreciseTimer.exe` را از [Releases](https://github.com/ZTOLH/precise-timer/releases) دانلود کنید و دو بار کلیک نمایید.
ساخت از منبع با کامپایلر C# تعبیه‌شده ویندوز (نیازی به SDK نیست):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
بررسی رفتار: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (عبارت `ALL_CHECKS_PASSED` چاپ می‌شود).

## نیازمندی‌های سیستم

ویندوز 10 / 11 (32/64 بیت) با .NET Framework 4.x (از ویندوز 10 1803 به بعد تعبیه‌شده).

## نکات

- داده دوره‌ها در `timer-data.json` کنار exe ذخیره می‌شود؛ از پوشه‌های فقط‌خواندنی مانند `C:\Program Files` پرهیز کنید.
- هنگام بسته بودن پنجره ساعت کار نمی‌کند؛ با باز کردن مجدد، آخرین زمان انباشته در حالت توقف موقت بازیابی می‌شود.

---

برای جزئیات کامل، تصاویر و نکات فنی به [مستندات کامل چینی](../../../README.md)

