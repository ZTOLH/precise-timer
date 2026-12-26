[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · **Azərbaycan** · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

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

[MIT](LICENSE) © ZTOLH

---

Bütün detallar, ekran görüntüləri və texniki qeydlər üçün baxın [Tam Çin sənədləri](README.md)

