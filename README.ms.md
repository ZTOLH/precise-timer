[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · **Bahasa Melayu** · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# PreciseTimer

Jam randik milisaat satu fail yang mudah alih dan tanpa kebergantungan untuk Windows. Fail exe 11 KB dibuka dengan klik dua kali dan hanya memerlukan .NET Framework 4.x terbina.

## Ciri Utama

- Paparan milisaat (HH:MM:SS.mmm) menggunakan Stopwatch / QueryPerformanceCounter, dikemas kini setiap 8 ms
- Mula / Jeda / Sambung tanpa kehilangan masa terkumpul
- Rekod pusingan dengan masa pecahan dan masa jumlah, pusingan terbaharu di atas
- Tetap semula semasa jeda; simpans automatik ke timer-data.json pada tindakan dan penutupan

## Mula Pantas

Muat turun `PreciseTimer.exe` daripada [Releases](https://github.com/ZTOLH/precise-timer/releases) dan klik dua kali.
Bina daripada sumber dengan pengkompil C# terbina Windows (tanpa SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Jalankan semakan tingkah laku: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (memaparkan `ALL_CHECKS_PASSED`).

## Keperluan Sistem

Windows 10 / 11 (32/64-bit) dengan .NET Framework 4.x (terbina sejak Windows 10 1803).

## Nota

- Data pusingan disimpan dalam `timer-data.json` bersebelahan dengan exe; elakkan folder baca sahaja seperti `C:\Program Files`.
- Jam tidak berjalan selagi tetingkap ditutup; dibuka semula akan memulihkan masa terakhir dalam keadaan jeda.

## Lesen & Penghargaan

[MIT](LICENSE) © ZTOLH

---

Untuk butiran lengkap, tangkapan skrin dan nota teknikal, lihat [Dokumentasi penuh bahasa Cina](README.md)

