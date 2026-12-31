[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ზუსტი დრო

ერთი ფაილიანი, პორტატული, ნულოვანი დამოკიდებულების მქონე მილიწამიანის ქრონიკული საათი Windows- ისთვის. 11 კბ exe მუშაობს ორმაგი დაჭერით და საჭიროებს მხოლოდ ჩაშენებულ.NET Framework 4.x.

## მახასიათებლები

- მილიწამიანი ჩვენება (HH:MM:SS.mmm) დამუხტული Stopwatch / QueryPerformanceCounter-ით, განახლებულია ყოველ 8 სმ-ში
- დაწყება / პაუზა / განახლება დაგროვილი დროის გარეშე
- ტურის ჩანაწერი, რომელიც აჩვენებს როგორც გაყოფილი დროს, ასევე მთლიან დროს. ბოლო ტური თავზე
- რეჟიმი შეჩერების დროს; ავტომატურად ინახება timer-data.json- ში მოქმედებებისა და გასვლისას

## სწრაფი დაწყება

გადმოწერეთ `PreciseTimer.exe` [Releases]-დან და ორჯერ დააჭირეთ მას.
შექმნა წყაროდან Windows C# კომპილატორის გამოყენებით (არ არის საჭირო SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
ჩაატარეთ ქცევის შემოწმება: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (გამოიწერება `ALL_CHECKS_PASSED`).

## მოთხოვნები

Windows 10 / 11 (32/64-ბიტიანი).NET Framework 4.x-ით (მასში შედის Windows 10 1803-ის შემდეგ).

## შენიშვნები

- Lap მონაცემები ინახება `timer-data.json`- ში exe- ს გვერდით; მოერიდეთ მხოლოდ წაკითხვის საქაღალდეებს, როგორიცაა `C:\Program Files`.
- საათი არ მუშაობს, როდესაც ფანჯარა დახურულია; ხელახალი გახსნა აღადგენს ბოლო გასულ დროს პაუზის მდგომარეობაში.

## ლიცენზია და კრედიტები

[MIT](../../../LICENSE) © ZTOLH

---

დამატებითი დეტალების, ეკრანის გადაღებების და სრული დოკუმენტაციისათვის იხილეთ [სრული გამარტივებული ჩინური README](../../../README.md)

