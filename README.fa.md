[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · **فارسی (ایران)** · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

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

برای جزئیات کامل، تصاویر و نکات فنی به [مستندات کامل چینی](README.md)

