[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Ճշգրիտ ժամացույց

Windows- ի համար մեկ ֆայլով, շարժական, զրոյական կախվածության միլիցկոնդային ժամացույց: 11 ԿԲ exe- ն աշխատում է կրկնակի սեղմումով եւ պահանջում է միայն ներկառուցված.NET Framework 4.x.

## Մատնտեսական հատկանիշներ

- Միլիսեկոնդային ցուցադրում (HH:MM:SS.mmm) ՝ հզորացված Stopwatch / QueryPerformanceCounter- ով, թարմացվում է յուրաքանչյուր 8 մս
- Սկսել / դադարեցնել / շարունակել առանց կուտակված ժամանակի կորստի
- Մոտակայության ձայնագրությունը ցույց է տալիս ինչպես բաժանված ժամանակը, այնպես էլ ընդհանուր ժամանակը, ամենավերջին շրջանը վերեւում
- Վերականգնել ընդմիջման ժամանակ. ավտոմատ կերպով պահում է timer-data.json գործողությունների եւ դուրս գալու դեպքում

## Արագ սկիզբ

`PreciseTimer.exe`-ը ներբեռնեք [Releases](https://github.com/ZTOLH/precise-timer/releases) կայքից եւ կրկնակի սեղմեք այն:
Կառուցել աղբյուրից ՝ օգտագործելով ներկառուցված Windows C # կոմպիլյատորը (ոչ մի SDK անհրաժեշտ):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Կատարել վարքագծի ստուգումներ. `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (տպագրում է `ALL_CHECKS_PASSED`):

## Պահանջանքներ

Windows 10 / 11 (32/64 բիթ) ՝.NET Framework 4.x- ի հետ (ներառված է Windows 10 1803- ից):

## Նշումներ

- Lap տվյալները պահվում են `timer-data.json`-ում exe-ի կողքին. խուսափեք միայն ընթերցման պանակներից, ինչպիսիք են `C:\Program Files`-ը:
- Ժամացույցը չի աշխատում, երբ պատուհանը փակ է: Վերաբացումը վերականգնում է դադարեցված վիճակում անցած վերջին ժամանակը:

## Պարտավորություն & Վարկ

[MIT](../../../LICENSE) © ZTOLH

---

Ավելի մանրամասն տեղեկություններ, սքրինշոթներ եւ ամբողջական փաստաթղթեր ստանալու համար կարող եք ծանոթանալ [Պարզացված չինական README](../../../README.md)

