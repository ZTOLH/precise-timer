[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · **Polski** · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# PreciseTimer

Jednoplikowy, przenośny stoper milisekundowy bez zależności dla Windows. Plik exe o rozmiarze 11 KB uruchamia się podwójnym kliknięciem i wymaga jedynie wbudowanego .NET Framework 4.x.

## Główne funkcje

- Wyświetlanie milisekund (HH:MM:SS.mmm) oparty na Stopwatch / QueryPerformanceCounter, odświeżany co 8 ms
- Start / Pauza / Wznawianie bez utraty narastającego czasu
- Rejestrowanie okrążeń z czasem międzyrzędowym i łącznym, najnowsze okrążenie na górze
- Reset podczas pauzy; automatyczny zapis do timer-data.json przy akcjach i zamknięciu

## Szybki start

Pobierz `PreciseTimer.exe` z [Releases](https://github.com/ZTOLH/precise-timer/releases) i kliknij go dwukrotnie.
Zbuduj ze źródeł przy użyciu wbudowanego kompilatora C# w Windows (bez SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Uruchom testy zachowania: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (wypisuje `ALL_CHECKS_PASSED`).

## Wymagania systemowe

Windows 10 / 11 (32/64-bit) z .NET Framework 4.x (wbudowany od Windows 10 1803).

## Uwagi

- Dane okrążeń są zapisywane w `timer-data.json` obok pliku exe; unikaj katalogów tylko do odczytu, np. `C:\Program Files`.
- Zegar nie biegnie, gdy okno jest zamknięte; po ponownym otwarciu przywraca ostatni upłynięty czas w stanie pauzy.

## Licencja i autorstwo

[MIT](LICENSE) © ZTOLH

---

Szczegóły, zrzuty ekranu i uwagi techniczne znajdziesz w [Pełna dokumentacja po chińsku](README.md)

