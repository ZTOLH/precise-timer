[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Windows-д зориулсан нэг файлтай, зөөврийн, тэг хамааралгүй миллисекунд хэмжигч. 11 KB exe нь давхар товшилтоор ажилладаг бөгөөд зөвхөн суулгасан.NET Framework 4.x хэрэгтэй.

## Үргэлж

- Секундомер / QueryPerformanceCounter-ээр ажилладаг миллисекундын дэлгэц (HH:MM:SS.mmm), 8 мс тутамд шинэчлэгддэг
- Хуримтлагдсан цаг алдалгүй эхлүүлэх / түр зогсоох / үргэлжлүүлэх
- Тойргийн бичлэг нь хуваах хугацаа болон нийт цагийг хоёуланг нь харуулж, хамгийн сүүлийн үеийн тойрог
- Түр зогссон үед дахин тохируулах; үйлдлүүд болон гарах үед timer-data.json-д автоматаар хадгалдаг

## Удахгүй эхлэх

[Releases](https://github.com/ZTOLH/precise-timer/releases)-аас `PreciseTimer.exe`-г татаж аваад давхар товшино уу.
Суурилуулсан Windows C# хөрвүүлэгчийг ашиглан эх сурвалжаас бүтээх (SDK шаардлагагүй):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Зан төлөвийн шалгалтыг ажиллуул: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED` хэвлэнэ).

## Шаардлага

.NET Framework 4.x-тэй Windows 10 / 11 (32/64 бит) (Windows 10 1803-аас хойш орсон).

## Хэвлэл

- Тойргийн өгөгдлийг exe-ийн хажууд `timer-data.json`-д хадгалдаг; `C:\Program Files` гэх мэт зөвхөн унших боломжтой фолдеруудаас зайлсхий.
- Цонх хаагдсан үед цаг ажиллахгүй; дахин нээх нь түр зогссон төлөвт өнгөрсөн хугацааг сэргээдэг.

## Лиценз & Сэтгэлэг

[MIT](../../../LICENSE) © ZTOLH

---

Дэлгэрэнгүй мэдээллийг, дэлгэцийн зураг болон бүрэн баримт бичгийг [БНХАУ-ын энгийн уншигч](../../../README.md)

