[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · **Türkçe** · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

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

Tüm ayrıntılar, ekran görüntüleri ve teknik notlar için bkz. [Tam Çince Belgeler](README.md)

