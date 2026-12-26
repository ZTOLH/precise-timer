[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer — Milisaniye Hassasiyetli Kronometre

Windows için tek dosyalık, taşınabilir, bağımlılıksız milisaniye kronometresi. 11 KB'lık exe çift tıkla çalışır ve yalnızca sistemde yerleşik .NET Framework 4.x gerektirir.

## Ana Özellikler

- Stopwatch / QueryPerformanceCounter tabanlı milisaniye gösterimi (HH:MM:SS.mmm), her 8 ms'de yenilenir
- Başlat / Duraklat / Devam ettir; duraklatmadan sonra biriken süre kaybolmaz
- Tur kaydı hem ara süreyi hem toplam süreyi birlikte gösterir, en yeni tur en üstte
- Duraklatılmışken sıfırlama; işlemlerde ve kapanışta timer-data.json'a otomatik kayıt

## Hızlı Başlangıç

[Releases](https://github.com/ZTOLH/precise-timer/releases) sayfasından `PreciseTimer.exe` dosyasını indirip çift tıklayın.
Windows'un yerleşik C# derleyicisiyle kaynaktan derleyin (SDK gerekmez):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Davranış doğrulaması: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (`ALL_CHECKS_PASSED` yazdırır).

## Sistem Gereksinimleri

.NET Framework 4.x ile Windows 10 / 11 (32/64-bit; Windows 10 1803'ten beri yerleşik).

## Notlar

- Tur verileri exe'nin yanındaki `timer-data.json` dosyasında saklanır; `C:\Program Files` gibi salt okunur klasörlerden kaçının.
- Pencere kapalıyken sayaç çalışmaz; yeniden açıldığında son biriken süre duraklatılmış durumda geri yüklenir.

---

Tüm ayrıntılar, ekran görüntüleri ve teknik notlar için bkz. [Tam Çince Belgeler](../../../README.md)

