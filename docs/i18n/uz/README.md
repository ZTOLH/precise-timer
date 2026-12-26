[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

[MIT](../../../LICENSE) © ZTOLH

---

Batafsil maʼlumot, ekran tasvirlari va texnik izohlar uchun qarang [Toʻliq Xitoy hujjatlari](../../../README.md)

