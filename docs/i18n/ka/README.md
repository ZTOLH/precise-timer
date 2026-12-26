[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ზუსტი დრო

ერთ ფაილური, პორტაბული, ნულოვანი დამოკიდებულების მილისეკონდური შეჩერებელი საათი Windows- ისთვის. 11 კბ exe მუშაობს ორჯერ დაჭერით და მხოლოდ საჭიროებს ჩაშენებულ.NET Framework 4.x- ს.

## მახასიათებლები

- მილიმეცენდიანი დისკრეფი (HH:MM:SS.mmm) Powered by Stopwatch / QueryPerformanceCounter, განახლებული ყოველ 8 ms
- დაწყება / პაუზა / განაახლება შეკრებილი დროის დაკარგვის გარეშე
- ტურის ჩანაწერი, სადაც ჩანს როგორც გაყოფილი დრო, ასევე სრული დრო. ბოლო ტური ზემოთ
- გადაყენება პაუზის დროს; ავტომატურად ინახება timer-data.json- ში მოქმედებებზე და გამოსვლაზე

## სწრაფი დაწყება

გადმოწერეთ `PreciseTimer.exe` [Releases](https://github.com/ZTOLH/precise-timer/releases) და დააჭირეთ მას ორჯერ.
შექმნა წყაროდან გამოყენებით ჩაშენებული Windows C # კომპილერი (არ არის საჭირო SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
ჩატარდეს ქცევის შემოწმება: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (დაბეჭდება `ALL_CHECKS_PASSED`).

## მოთხოვნები

Windows 10 / 11 (32/64-bit).NET Framework 4.x (შემატება Windows 10 1803-დან).

## შენიშვნები

- Lap მონაცემები შენახულია `timer-data.json` exe- ს გვერდით; მოერიდეთ მხოლოდ წაკითხვის საქაღალდეებს, როგორიცაა `C:\Program Files`.
- საათი არ მუშაობს, სანამ ფანჯარა დაკეტილია; ხელახლა გახსნა აღადგენს ბოლო დროს გატარებულ დროს პაუზირებულ მდგომარეობაში.

## ლიცენზია და კრედიტები

[MIT](../../../LICENSE) © ZTOLH

---

დამატებითი დეტალების, ეკრანის გადაღებების და სრული დოკუმენტაციისათვის იხილეთ [სრული გამარტივებული ჩინური README](../../../README.md)

