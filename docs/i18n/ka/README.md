[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

ერთი ფაილის, პორტატული, ნულოვანი დამოკიდებულების მილიწამიანი წამზომი Windows-ისთვის. 11 KB exe მუშაობს ორჯერ დაწკაპუნებით და სჭირდება მხოლოდ ჩაშენებული.NET Framework 4.x.

## მახასიათებლები

- მილიწამიანი ეკრანი (HH:MM:SS.mmm) უზრუნველყოფილია წამზომით / QueryPerformanceCounter, განახლდება ყოველ 8 ms
- დაწყება / პაუზა / განახლება დაგროვილი დროის დაკარგვის გარეშე
- წრის ჩანაწერი, რომელიც აჩვენებს როგორც გაყოფილ დროს, ასევე მთლიან დროს, უახლესი წრე ზემოთ
- გადატვირთვა პაუზის დროს; ავტომატურად ინახავს timer-data.json-ში მოქმედებებზე და გასვლაზე

## სწრაფი დაწყება

ჩამოტვირთეთ `PreciseTimer.exe` [Releases] (https://github.com/ZTOLH/precise-timer/releases)-დან და ორჯერ დააწკაპუნეთ მასზე.
შექმენით წყაროდან ჩაშენებული Windows C# შემდგენელის გამოყენებით (SDK არ არის საჭირო):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
გაუშვით ქცევითი შემოწმებები: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (ბეჭდავს `ALL_CHECKS_PASSED`).

## მოთხოვნები

Windows 10 / 11 (32/64 ბიტიანი).NET Framework 4.x-ით (შედის Windows 10 1803-დან).

## შენიშვნები

- ლაპ მონაცემები ინახება `timer-data.json`-ში exe-ის გვერდით; მოერიდეთ მხოლოდ წაკითხვადი საქაღალდეებს, როგორიცაა `C:\Program Files`.
- საათი არ მუშაობს ფანჯრის დახურვისას; ხელახალი გახსნა აღადგენს ბოლო გასულ დროს შეჩერებულ მდგომარეობაში.

## ლიცენზია და კრედიტები

[MIT](../../../LICENSE) © ZTOLH

---

დამატებითი დეტალების, ეკრანის გადაღებების და სრული დოკუმენტაციისათვის იხილეთ [სრული გამარტივებული ჩინური README](../../../README.md)

