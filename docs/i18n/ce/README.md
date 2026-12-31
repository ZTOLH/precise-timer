[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Нэг файл, портабель, нөлдөр үзэгдэх миллисекундийн тайммер Windows-д. 11 KB exe-г дуудахад барих болно, 4.x-ийн байгуулалтын.NET Framework-т хэрэглээгээ өгөх хэрэгтэй.

## Функции

- Миллисекундийн үзэгдэх (HH:MM:SS.mmm) Stopwatch / QueryPerformanceCounter-аар, 8 мс-ийн түр хүлээн авах
- Хаалттай байна, хүлээж үзэх үйлдэлд хүлээж үзэх хугацаагаар үлдэгдэх
- Лапын үзэгдэх үйлдэл нь хуваалцан хугацаагаар, бүх хугацаагаар үзэгдэж, зөвхөн хамгийн жинхэнэ лап нь төгсөлтөө үзэгдэх
- Хаалттай байна, үйлдэл эсвэл илгээгдэхэд автоматад хадгалахыг төлөөлөх, timer-data.json-д хадгалах

## Quick Start

[ЗТП1З](https://github.com/ZTOLH/precise-timer/releases) -ийг ЗТП0З-тэй харах болно, түүнийг дуудаад үзэх
Байгуулалтын Windows C# компиляторыг ашиглаж (SDK-г хэрэглэхгүй):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Үйлдэлтэй үзэгдэх: ЗТП0З (ЗТП1З-ийг хэвлэнэ)

## Рекомендации

Windows 10 / 11 (32/64-бит).NET Framework 4.x (Windows 10 1803-д агуулагдсан)

## Ноты

- Лапын мэдээлэл ЗТП0З-д байна, exe-тэй харах болно; ЗТП1З-ийн хүчний хүсэлтэй үзэгдэхгүй
- Хаалттай байна, хүсэлтэй үзэгдэхэд хүлээж үзэх хугацаагаар үлдэгдэх; үзэгдэхэд өмнөх хугацаагаар үлдэгдэх

## Licence & Credits

[MIT](../../../LICENSE) © ZTOLH

---

For more details, screenshots and full documentation, see the Detailed description of this page. [Simplified Chinese README](../../../README.md)

