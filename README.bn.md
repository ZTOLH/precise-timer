[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · **বাংলা** · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# PreciseTimer — নিখুঁত টাইমার

Windows-এর জন্য একক-ফাইল, পোর্টেবল, শূন্য-নির্ভরতা মিলিসেকেন্ড স্টপওয়াচ। 11 KB-এর exe ডাবল-ক্লিকেই চলে এবং কেবল অন্তর্নির্মিত .NET Framework 4.x প্রয়োজন।

## মূল বৈশিষ্ট্য

- Stopwatch / QueryPerformanceCounter-ভিত্তিক মিলিসেকেন্ড প্রদর্শন (HH:MM:SS.mmm), প্রতি 8 ms-এ সতেজ
- স্টার্ট / পজ / রিজিউম; পজের পর সঞ্চিত সময় হারায় না
- ল্যাপ রেকর্ডে স্প্লিট সময় ও মোট সময় দুইই দেখায়, নতুন ল্যাপ সবচেয়ে উপরে
- পজ অবস্থায় রিসেট; অ্যাকশন ও বন্ধের সময় timer-data.json-এ স্বয়ংক্রিয়ভাবে সংরক্ষণ

## দ্রুত শুরু

[Releases](https://github.com/ZTOLH/precise-timer/releases) থেকে `PreciseTimer.exe` ডাউনলোড করে ডাবল-ক্লিক করুন।
Windows-এর অন্তর্নির্মিত C# কম্পাইলার দিয়ে সোর্স থেকে বিল্ড করুন (SDK লাগবে না):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
আচরণ যাচাই: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (`ALL_CHECKS_PASSED` প্রিন্ট হয়)।

## সিস্টেম প্রয়োজনীয়তা

Windows 10 / 11 (32/64-বিট), .NET Framework 4.x সহ (Windows 10 1803 থেকে অন্তর্নির্মিত)।

## নোট

- ল্যাপ ডেটা exe-র পাশে `timer-data.json`-এ থাকে; `C:\Program Files`-এর মতো পড়া-only ফোল্ডার এড়িয়ে চলুন।
- উইন্ডো বন্ধ থাকলে ঘড়ি চলে না; আবার খুললে শেষ সঞ্চিত সময় পজ অবস্থায় ফিরে আসে।

---

বিস্তারিত, স্ক্রিনশট ও প্রযুক্তিগত তথ্যের জন্য দেখুন [সম্পূর্ণ চীনা ডকুমেন্টেশন](README.md)

