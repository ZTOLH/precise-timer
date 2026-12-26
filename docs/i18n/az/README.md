[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Windows üçün tək fayllı, daşınabilir, asılılıqsız millisaniyə dayandırıcısı. 11 KB-lıq exe iki dəfə kliklə açılır və yalnız daxili .NET Framework 4.x tələb edir.

## Əsas Xüsusiyyətlər

- Stopwatch / QueryPerformanceCounter əsaslı millisaniyə göstəricisi (HH:MM:SS.mmm), hər 8 ms yenilənir
- Başlat / Dayandır / Davam et — toplanmış vaxt itirilmədən
- Həm ara vaxtı, həm ümumi vaxtı göstərən dövrə qeydi, ən yeni dövrə yuxarıda
- Dayandırılmışkən sıfırlama; əməliyyatlar və bağlanma zamanı timer-data.json-a avtomatik saxlama

## Sürətli Başlanğıc

[Releases](https://github.com/ZTOLH/precise-timer/releases) səhifəsindən `PreciseTimer.exe` faylını yükləyin və iki dəfə klikləyin.
Windows-un daxili C# kompilyatoru ilə mənbədən qurun (SDK lazım deyil):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Davranış yoxlamalarını işə salın: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (`ALL_CHECKS_PASSED` yazdırır).

## Sistem Tələbləri

.NET Framework 4.x olan Windows 10 / 11 (32/64-bit). Windows 10 1803-dən etibarən daxildir.

## Qeydlər

- Dövrə məlumatları exe-nin yanındakı `timer-data.json` faylında saxlanılır; `C:\Program Files` kimi yalnız oxuna bilən qovluqlardan çəkinin.
- Pəncərə bağlıykən saat işləmir; yenidən açılanda son keçən vaxt dayandırılmış vəziyyətdə bərpa olunur.

## Lisenziya və Kreditlər

[MIT](../../../LICENSE) © ZTOLH

---

Bütün detallar, ekran görüntüləri və texniki qeydlər üçün baxın [Tam Çin sənədləri](../../../README.md)

