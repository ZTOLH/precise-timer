[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

[MIT](../../../LICENSE) © ZTOLH

---

Για όλες τις λεπτομέρειες, στιγμιότυπα και τεχνικές σημειώσεις, δείτε [Πλήρης τεκμηρίωση στα κινεζικά](../../../README.md)

