[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Тодорхой цаг хугацаа

Windows-ийн нэг файлын, тээвэртэй, нуруу хамааралтай милли секундний хөөцөлдөх цаг. 11 KB exe нь хоёр давхар түрүүгээр ажилладаг бөгөөд зөвхөн.NET Framework 4.x-ийг ашиглаж байна.

## Үргэлж

- Миллисекундын дэлгэц (HH:MM:SS.mmm) нь Stopwatch / QueryPerformanceCounter-ийн эрчим хүчээр ажилладаг бөгөөд 8 мс тутамд шинэчлэгддэг
- Барилга / Халдаан / Цаашид цаг алдагдахгүй
- Дээрх мөрийн бичгийн дагуу хуваагдсан цаг болон нийт цаг, хамгийн сүүлийн мөрийг дээд хэсэгт
- Хөөцөлдөх үедээ сэргээж, автомат үнэлгээ хийх

## Удахгүй эхлэх

[Releases](https://github.com/ZTOLH/precise-timer/releases-ээс `PreciseTimer.exe`-ийг татаж, дундаж клик хий.
Windows C# компиляроор эх үүсвэрээс бүтээн байгуулалт хий (SDK шаардлагагүй):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Хувьцаах заншил: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED` хэвлэх)

## Шаардлага

.NET Framework 4.x-тэй Windows 10 / 11 (32/64-bit) (Windows 10 1803 оноос хойш багтаж байна).

## Хэвлэл

- Захиргааны өгөгдлийг exe-ийн дэргэд `timer-data.json`-д хадгалдаг; `C:\Program Files` зэрэг зөвхөн уншигч хуудаснуудаас зайлсхийх.
- Хонкон хаагдсаны дараа цаг ажилдаггүй.

## Лиценз & Сэтгэлэг

[MIT](../../../LICENSE) © ZTOLH

---

Дэлгэрэнгүй мэдээллийг, дэлгэцийн зураг болон бүрэн баримт бичгийг [БНХАУ-ын энгийн уншигч](../../../README.md)

