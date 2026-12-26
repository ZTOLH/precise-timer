[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · **Oʻzbekcha** · [繁體中文](README.zh-TW.md)

# PreciseTimer

Windows uchun bitta faylli, koʻchma, bogʻliqliksiz millisekund taymeri. 11 KB li exe ikki marta bosish bilan ochiladi va faqat oʻrnatilgan .NET Framework 4.x ni talab qiladi.

## Asosiy xususiyatlar

- Stopwatch / QueryPerformanceCounter asosidagi millisekund koʻrsatkichi (HH:MM:SS.mmm), har 8 ms yangilanadi
- Boshlash / Toʻxtatib turish / Davom ettirish — yigʻilgan vaqt yoʻqolmasdan
- Araliq va umumiy vaqtni koʻrsatuvchi aylana yozuvi, eng soʻnggi aylana yuqorida
- Toʻxtatilgan paytda qayta oʻrnatish; amallar va yopishda timer-data.json ga avtomatik saqlash

## Tez boshlash

[Releases](https://github.com/ZTOLH/precise-timer/releases) sahifasidan `PreciseTimer.exe` ni yuklab olib ikki marta bosing.
Windowsning oʻrnatilgan C# kompilyatori bilan manbadan quring (SDK kerak emas):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Xatti-harakat tekshiruvlarini ishga tushiring: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (`ALL_CHECKS_PASSED` chiqaradi).

## Tizim talablari

.NET Framework 4.x li Windows 10 / 11 (32/64-bit). Windows 10 1803 dan boshlab oʻrnatilgan.

## Izohlar

- Aylana maʼlumotlari exe yonidagi `timer-data.json` faylida saqlanadi; `C:\Program Files` kabi faqat oʻqish papkalaridan saqlaning.
- Oyna yopiq boʻlganda soat yurmaydi; qayta ochilganda oxirgi oʻtgan vaqt toʻxtatilgan holatda tiklanadi.

## Litsenziya va eʼtirof

[MIT](LICENSE) © ZTOLH

---

Batafsil maʼlumot, ekran tasvirlari va texnik izohlar uchun qarang [Toʻliq Xitoy hujjatlari](README.md)

