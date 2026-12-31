[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Тодорхой таймер

Windows-д зориулсан нэг файл, зөөвөрлөх, нөлөөт хамааралтай миллисекундны хяналтын цаг. 11 KB exe нь хоёр дахин товчлуулснаар ажилладаг бөгөөд зөвхөн.NET Framework 4.x суурьшилтай шаардлагатай.

## Үргэлж

- Мили секундын үзүүлэлт (HH:MM:SS.mmm) Stopwatch / QueryPerformanceCounter-ээр ажилладаг, 8 мс тутамд шинэчлэгддэг
- Цаг хугацаа алдагдалгүй эхлэх / зогсоох / үргэлжлүүлэн ажиллах
- Засварлах дугаар нь хуваагдсан цаг болон нийт цагийг харуулж, хамгийн сүүлд хийсэн дугуй
- Товчхондоо зогсоосон үед сэргээх; үйлдэл болон гарахдаа timer-data.json дээр автозахирах

## Удахгүй эхлэх

`PreciseTimer.exe`-ийг [Releases](https://github.com/ZTOLH/precise-timer/releases) -аас татаж аваад хоёр удаа дарна уу.
Windows C# компайлер ашиглаж эх сурвалжаас бүтээх (SDK шаардлагагүй):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
ЗTP0Z (ЗТП1Z хэвлэнэ) үйлдлийн шалгалтыг явуулна.

## Шаардлага

Windows 10 / 11 (32/64-bit) нь.NET Framework 4.x (Windows 10 1803-аас хойш багтагдсан).

## Хэвлэл

- Lap өгөгдлийг exe-ийн хажууд `timer-data.json`-д хадгалдаг. `C:\Program Files` гэх мэт зөвхөн унших папкаас зайлсхийх хэрэгтэй.
- Цонх хаалттай байхад цаг нь ажиллахгүй; дахин нээх нь түр зуурын байдалд хамгийн сүүлд өнгөрч байсан цагийг сэргээдэг.

## Лиценз & Сэтгэлэг

[MIT](../../../LICENSE) © ZTOLH

---

Дэлгэрэнгүй мэдээллийг, дэлгэцийн зураг болон бүрэн баримт бичгийг [БНХАУ-ын энгийн уншигч](../../../README.md)

