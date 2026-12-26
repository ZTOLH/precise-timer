[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · **മലയാളം** · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# PreciseTimer

Windows-യ്ക്കുള്ള ഒറ്റ ഫയൽ, പോർട്ടബിൾ, ഡിപൻഡൻസി ഇല്ലാത്ത മില്ലിസെക്കൻഡ് സ്റ്റോപ്പ് വാച്ച്. 11 KB exe ഇരട്ട ക്ലിക്കിൽ തുറക്കുകയും അന്തർനിർമ്മിത .NET Framework 4.x മാത്രം ആവശ്യപ്പെടുകയും ചെയ്യുന്നു.

## പ്രധാന സവിശേഷതകൾ

- Stopwatch / QueryPerformanceCounter അടിസ്ഥാനമാക്കിയ മില്ലിസെക്കൻഡ് പ്രദർശനം (HH:MM:SS.mmm), 8 ms ഓരോന്നായി പുതുക്കുന്നു
- ആരംഭം / താൽക്കാലികം / തുടർച്ച — സഞ്ചിത സമയം നഷ്ടപ്പെടാതെ
- സ്പ്ലിറ്റ് സമയവും ആകെ സമയവും കാണിക്കുന്ന ലാപ് രേഖപ്പെടുത്തൽ, ഏറ്റവും പുതിയ ലാപ് മുകളിൽ
- താൽക്കാലികമായ മുമ്പ് റീസെറ്റ്; പ്രവർത്തനങ്ങളിലും അടയ്ക്കുമ്പോഴും timer-data.json-ലേക്ക് യാന്ത്രിക സംരക്ഷണം

## വേഗത്തിലുള്ള തുടക്കം

[Releases](https://github.com/ZTOLH/precise-timer/releases) നിന്ന് `PreciseTimer.exe` ഡൗൺലോഡ് ചെയ്ത് ഇരട്ട ക്ലിക്ക് ചെയ്യുക.
Windows-ന്റെ അന്തർനിർമ്മിത C# കമ്പൈലർ ഉപയോഗിച്ച് ഉറവിടത്തിൽ നിന്ന് നിർമ്മിക്കുക (SDK ആവശ്യമില്ല):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
പെരുമാറ്റ പരിശോധന നടത്തുക: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (`ALL_CHECKS_PASSED` പ്രദർശിപ്പിക്കും).

## സിസ്റ്റം ആവശ്യകതകൾ

.NET Framework 4.x ഉള്ള Windows 10 / 11 (32/64-ബിറ്റ്). Windows 10 1803 മുതൽ ഇത് അന്തർനിർമ്മിതമാണ്.

## കുറിപ്പുകൾ

- ലാപ് ഡാറ്റ exe-ന്റെ അടുത്തുള്ള `timer-data.json`-ൽ സംരക്ഷിക്കുന്നു; `C:\Program Files` പോലുള്ള റീഡ്-ഒൺലി ഫോൾഡറുകൾ ഒഴിവാക്കുക.
- ജാലകം അടച്ചിരിക്കുമ്പോൾ ഘടികാരം ഓടുന്നില്ല; വീണ്ടും തുറക്കുമ്പോൾ അവസാന കഴിഞ്ഞ സമയം താൽക്കാലികാവസ്ഥയിൽ തിരിച്ചെടുക്കുന്നു.

## ലൈസൻസും അംഗീകാരവും

[MIT](LICENSE) © ZTOLH

---

പൂർണ്ണ വിവരങ്ങൾ, സ്ക്രീൻഷോട്ടുകൾ, സാങ്കേതിക കുറിപ്പുകൾ എന്നിവയ്ക്കായി കാണുക [പൂർണ്ണ ചൈനീസ് ഡോക്യുമെന്റേഷൻ](README.md)

