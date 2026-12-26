[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · **Bahasa Indonesia** · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# PreciseTimer — Stopwatch Milidetik Presisi

Stopwatch milidetik satu berkas, portabel, tanpa dependensi untuk Windows. File exe 11 KB langsung jalan dengan klik ganda dan hanya membutuhkan .NET Framework 4.x bawaan sistem.

## Fitur Utama

- Tampilan milidetik (HH:MM:SS.mmm) berbasis Stopwatch / QueryPerformanceCounter, diperbarui tiap 8 ms
- Mulai / Jeda / Lanjutkan tanpa kehilangan akumulasi waktu
- Catatan lap menampilkan waktu split dan total sekaligus, lap terbaru di paling atas
- Atur ulang saat dijeda; otomatis menyimpan ke timer-data.json saat beroperasi dan saat ditutup

## Mulai Cepat

Unduh `PreciseTimer.exe` dari [Releases](https://github.com/ZTOLH/precise-timer/releases) lalu klik ganda.
Bangun dari sumber dengan kompilator C# bawaan Windows (tanpa SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Jalankan uji perilaku: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (mencetak `ALL_CHECKS_PASSED`).

## Persyaratan Sistem

Windows 10 / 11 (32/64-bit) dengan .NET Framework 4.x (bawaan sejak Windows 10 1803).

## Catatan

- Data lap disimpan di `timer-data.json` di sebelah exe; hindari folder hanya-baca seperti `C:\Program Files`.
- Jam tidak berjalan saat jendela ditutup; membuka kembali memulihkan waktu terakhir dalam keadaan dijeda.

---

Untuk detail lengkap, tangkapan layar dan catatan teknis, lihat [Dokumentasi lengkap bahasa Mandarin](README.md)

