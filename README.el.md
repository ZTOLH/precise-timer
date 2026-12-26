[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · **Ελληνικά** · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# PreciseTimer

Μονοαρχείο, φορητός χρονομετρητής χιλιοστών του δευτερολέπτου χωρίς εξαρτήσεις για Windows. Το εκτελέσιμο των 11 KB ξεκινά με διπλό κλικ και χρειάζεται μόνο το ενσωματωμένο .NET Framework 4.x.

## Κύρια χαρακτηριστικά

- Εμφάνιση χιλιοστών (HH:MM:SS.mmm) με Stopwatch / QueryPerformanceCounter, ανανέωση κάθε 8 ms
- Έναρξη / Παύση / Συνέχεια χωρίς απώλεια του συσσωρευμένου χρόνου
- Καταγραφή γύρων με χρόνο γύρου και συνολικό χρόνο, νεότερος γύρος στην κορυφή
- Επαναφορά κατά την παύση· αυτόματη αποθήκευση στο timer-data.json σε ενέργειες και κλείσιμο

## Γρήγορη εκκίνηση

Κατεβάστε το `PreciseTimer.exe` από τα [Releases](https://github.com/ZTOLH/precise-timer/releases) και κάντε διπλό κλικ.
Δημιουργήστε από τον πηγαίο κώδικα με τον ενσωματωμένο μεταγλωττιστή C# των Windows (δεν χρειάζεται SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Εκτελέστε ελέγχους συμπεριφοράς: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (εκτυπώνει `ALL_CHECKS_PASSED`).

## Απαιτήσεις συστήματος

Windows 10 / 11 (32/64-bit) με .NET Framework 4.x (ενσωματωμένο από το Windows 10 1803).

## Σημειώσεις

- Τα δεδομένα γύρων αποθηκεύονται στο `timer-data.json` δίπλα στο exe· αποφύγετε φακέλους μόνο για ανάγνωση όπως `C:\Program Files`.
- Το ρολόι δεν τρέχει όσο το παράθυρο είναι κλειστό· στο ξανάνοιγμα επαναφέρεται ο τελευταίος χρόνος σε κατάσταση παύσης.

## Άδεια και ευχαριστίες

[MIT](LICENSE) © ZTOLH

---

Για όλες τις λεπτομέρειες, στιγμιότυπα και τεχνικές σημειώσεις, δείτε [Πλήρης τεκμηρίωση στα κινεζικά](README.md)

