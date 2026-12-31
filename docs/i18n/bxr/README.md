[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Windows-ай 1 файлтай, зөөритэй, хараагүй милисекундна секундын тоологшо. 11 KB exe хоёр дахин дайрахада хүдэлнэ ба ондоо бэшэ.NET Framework 4.x хэрэгтэй.

## Түнхэнэй

- Millisecond display (HH:MM:SS.mmm) powered by Stopwatch / QueryPerformanceCounter, refreshed every 8 ms
- Эхил / Пауза / Дабаха гүйсэдхэһэн сагтаа алдангүй
- Лап репортаж, дунда болон бүхэли сагтаа харуулдаг, шэнэ лапа дээгүүр
- Түгшээхэ үдхэһэн үедэ; автоматикоор timer-data.json руу хадхадаг, хэрэглэлтэнүүд болон гарахада

## Шэнэхээн

`PreciseTimer.exe`-ые [Releases](https://github.com/ZTOLH/precise-timer/releases)һаа татажа абаа, дараань хоёр дахин дайра.
Үглөөнэй 10:30 hууриһаа хойшо
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Үхибүүнэй 1-дэхи һург `powershell -ExecutionPolicy Bypass -File.\validate.ps1` уулиин (ЗХУ) `ALL_CHECKS_PASSED` гэшүүд.

## Бүтэгдэл

Windows 10/11 (32/64-бит) ба.NET Framework 4.x (Windows 1803-һаа хойшо ороһон).

## Номууд

- Лап дата `timer-data.json`-дэ exe хажууда хадхагдана; ондоошье уншагдаа һаань, `C:\Program Files`-тэй адилаар.
- Гэрээн заһабарилхадаа, цаг хүдэлдэггүй; дахин нээгдэхэдэ, һүүлшын үнгэрһэн сагтаа буусаха.

## Лиценз ба шагналнууд

[MIT](../../../LICENSE) © ZTOLH

---

Тоон баримтанууд, зурагууд болон бусад дэлгэрэнгы мэдээнүүдые харахада, үзэхэ хэрэгтэй [Түнхэн уянгаталан бэшэһэн хятад README](../../../README.md)

