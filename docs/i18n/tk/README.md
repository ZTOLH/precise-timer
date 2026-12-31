[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Windows üçin tek fayl, portabil, sıfır ehtiyacın millisecond saatçısı. 11 KB exe double-click bilen 4.x.NET Framework 4.x bilen.

## Öňki aýratynlyklar

- Millisecond törä (HH:MM:SS.mmm) Stopwatch / QueryPerformanceCounter bilen, her 8 ms yenilener.
- Başlatma / Durdurma / Devam etmek üçin toplam zaman yoxlanmaz.
- Lap qeydini toplam vaxt va split vaxt göstərən, en yeni lap üşen.
- Durdurulmuş vaxtında sıfırla; eylemler və çıxışda otomatik timer-data.json-ga saqlanır.

## Tizden başlamak

[Işləmələr](https://github.com/ZTOLH/precise-timer/releases) tərəfindən `PreciseTimer.exe` indi indi yükləyin və onu double-click edin.
İçin Windows C# kompilyatorını istifadə edərək əsasdan əsasdan yaratın (SDK ehtiyac yoxdur):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Təsirli təsirləri yoxla: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED` ni çap edir).

## Çykgytlar

Windows 10 / 11 (32/64-bit).NET Framework 4.x (Windows 10 1803-dan sonra daxil edilir).

## Ýapyklamalar

- Lap məlumatları exe yaxın `timer-data.json`-da saxlanılır; `C:\Program Files` kimi oxuq olmayan mövzuları qeyd etməyin.
- Qapalı olduqda saat işləməz; yenidən açmaq, əvvəlki elaqe vaxtını dəyişdirir.

## Lisans we kreditler

[MIT](../../../LICENSE) © ZTOLH

---

Galyberse - de, bu barada köpräk bilmek üçin [Gümraçlanan Çinçe okamak](../../../README.md)

