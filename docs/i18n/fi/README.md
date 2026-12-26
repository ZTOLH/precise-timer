[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

[MIT](../../../LICENSE) © ZTOLH

---

Kaikki yksityiskohdat, kuvakaappaukset ja tekniset muistiinpanot löytyvät tiedostosta [Täydellinen kiinankielinen dokumentaatio](../../../README.md)

