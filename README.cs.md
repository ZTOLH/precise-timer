[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · **Čeština** · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# PreciseTimer

Jednosouborové přenosné stopky s milisekundovým rozlišením bez závislostí pro Windows. Spustitelný soubor o velikosti 11 KB se otevře dvojklikem a vyžaduje pouze vestavěný .NET Framework 4.x.

## Hlavní funkce

- Zobrazení milisekund (HH:MM:SS.mmm) pomocí Stopwatch / QueryPerformanceCounter, obnovování každých 8 ms
- Start / Pozastavení / Pokračování bez ztráty nahromaděného času
- Zaznamenávání kol s dílčím i celkovým časem, nejnovější kolo nahoře
- Reset během pozastavení; automatické ukládání do timer-data.json při akcích a ukončení

## Rychlý start

Stáhněte `PreciseTimer.exe` z [Releases](https://github.com/ZTOLH/precise-timer/releases) a dvojklikněte na něj.
Sestavte ze zdrojů pomocí vestavěného C# kompilátoru Windows (SDK není třeba):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Spusťte ověření chování: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (vypíše `ALL_CHECKS_PASSED`).

## Systémové požadavky

Windows 10 / 11 (32/64bit) s .NET Framework 4.x (součástí od Windows 10 1803).

## Poznámky

- Údaje o kolech se ukládají do `timer-data.json` vedle exe; vyhněte se složkám jen pro čtení, např. `C:\Program Files`.
- Hodiny neběží, dokud je okno zavřené; po znovuotevření obnoví poslední uplynulý čas v pozastaveném stavu.

## Licence a poděkování

[MIT](LICENSE) © ZTOLH

---

Podrobnosti, snímky obrazovky a technické poznámky najdete v [Úplná čínská dokumentace](README.md)

