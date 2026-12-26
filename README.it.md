[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · **Italiano** · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# PreciseTimer — cronometro a millisecondi

Un cronometro a millisecondi per Windows a file singolo, portatile e senza dipendenze. L'exe da 11 KB si avvia con un doppio clic e richiede solo il .NET Framework 4.x già presente nel sistema.

## Funzionalità principali

- Visualizzazione ai millisecondi (HH:MM:SS.mmm) tramite Stopwatch, aggiornata ogni 8 ms
- Avvia / Pausa / Riprendi senza perdere il tempo accumulato
- Giri con tempo parziale e totale, il più recente in cima
- Reimposta durante la pausa; salvataggio automatico in timer-data.json

## Avvio rapido

Scarica `PreciseTimer.exe` da [Releases](https://github.com/ZTOLH/precise-timer/releases) e fai doppio clic.
Compila dal sorgente con il compilatore C# integrato di Windows (nessun SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Verifica comportamentale: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (stampa `ALL_CHECKS_PASSED`).

## Requisiti

Windows 10 / 11 (32/64 bit) con .NET Framework 4.x (incluso da Windows 10 1803).

## Note

- I dati sono salvati in `timer-data.json` accanto all'exe; evita cartelle senza permessi di scrittura come `C:\Program Files`.
- Il tempo non scorre a finestra chiusa; alla riapertura riprende in pausa.

## Licenza e crediti

[MIT](LICENSE) © ZTOLH

---

Per dettagli completi, screenshot e note tecniche, consultare [Documentazione completa in cinese](README.md)
