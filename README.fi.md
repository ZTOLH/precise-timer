[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · **Suomi** · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# PreciseTimer

Yksitiedostoinen, siirrettävä millisekuntisekuntikello ilman riippuvuuksia Windowsille. 11 kt:n exe käynnistyy kaksoisklikkauksella ja tarvitsee vain sisäänrakennetun .NET Framework 4.x:n.

## Pääominaisuudet

- Millisekuntinäyttö (HH:MM:SS.mmm) Stopwatch / QueryPerformanceCounter -kellolla, päivittyy 8 ms välein
- Käynnistä / Tauko / Jatka ilman kertyneen ajan menetystä
- Kierrosten tallennus sekä väliajalla että kokonaisajalla, uusin kierros ylimpänä
- Nollaus tauon aikana; automaattinen tallennus tiedostoon timer-data.json toimintojen ja sulkemisen yhteydessä

## Pikakäynnistys

Lataa `PreciseTimer.exe` osoitteesta [Releases](https://github.com/ZTOLH/precise-timer/releases) ja kaksoisklikkaa.
Käännä lähdekoodista Windowsin sisäänrakennetulla C#-kääntäjällä (SDK:ta ei tarvita):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Suorita toimintatarkistukset: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (tulostaa `ALL_CHECKS_PASSED`).

## Järjestelmävaatimukset

Windows 10 / 11 (32/64-bittinen) ja .NET Framework 4.x (sisältyy Windows 10 1803:sta alkaen).

## Huomautukset

- Kierrostiedot tallentuvat `timer-data.json`-tiedostoon exe:n viereen; vältä vain-luku-kansioita kuten `C:\Program Files`.
- Kello ei käy ikkunan ollessa suljettuna; uudelleen avattaessa viimeisin kulunut aika palautuu tauotetussa tilassa.

## Lisenssi ja kiitokset

[MIT](LICENSE) © ZTOLH

---

Kaikki yksityiskohdat, kuvakaappaukset ja tekniset muistiinpanot löytyvät tiedostosta [Täydellinen kiinankielinen dokumentaatio](README.md)

