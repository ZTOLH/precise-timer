[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · **Nederlands** · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# PreciseTimer

Een bestandloze, draagbare milliseconden-stopwatch zonder afhankelijkheden voor Windows. De 11 KB exe start met een dubbele klik en vereist alleen de ingebouwde .NET Framework 4.x.

## Belangrijkste functies

- Millisecondenweergave (HH:MM:SS.mmm) aangedreven door Stopwatch / QueryPerformanceCounter, elke 8 ms ververst
- Start / Pauze / Hervatten zonder verlies van de opgebouwde tijd
- Rondregistratie met zowel splitsingstijd als totale tijd, nieuwste ronde bovenaan
- Resetten terwijl gepauzeerd; automatisch opslaan naar timer-data.json bij acties en afsluiten

## Snel aan de slag

Download `PreciseTimer.exe` via [Releases](https://github.com/ZTOLH/precise-timer/releases) en dubbelklik erop.
Bouw vanuit de broncode met de ingebouwde C#-compiler van Windows (geen SDK nodig):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Voer gedragscontroles uit: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (toont `ALL_CHECKS_PASSED`).

## Systeemvereisten

Windows 10 / 11 (32/64-bit) met .NET Framework 4.x (standaard aanwezig sinds Windows 10 1803).

## Opmerkingen

- Rondegegevens worden opgeslagen in `timer-data.json` naast de exe; vermijd alleen-lezen mappen zoals `C:\Program Files`.
- De klok loopt niet zolang het venster gesloten is; bij heropenen wordt de laatste verstreken tijd in gepauzeerde toestand hersteld.

## Licentie & bronvermelding

[MIT](LICENSE) © ZTOLH

---

Alle details, schermafbeeldingen en technische notities vindt u in [Volledige Chinese documentatie](README.md)

