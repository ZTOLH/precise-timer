[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Ճշգրիտ ժամանակացույց

Windows- ի համար մեկ ֆայլի, բեռնափոխադրվող, զրոյական կախվածության միլիսեդուարդային կանգառային ժամացույց: 11 KB exe- ն աշխատում է կրկնակի սեղմմամբ եւ միայն անհրաժեշտ է ներկառուցված.NET Framework 4.x.

## Մատնտեսական հատկանիշներ

- Միլիսիկոնդային ցուցադրություն (HH:MM:SS.mmm) ՝ Powered by Stopwatch / QueryPerformanceCounter, թարմացվում է յուրաքանչյուր 8 ms
- Սկսել / դադարեցնել / վերսկսել առանց կուտակված ժամանակի կորստի
- Գնդակի ձայնագրությունը ցույց է տալիս ինչպես բաժանված ժամանակը, այնպես էլ ընդհանուր ժամանակը, ամենավերջին շրջանը վերեւում
- Վերաոճադրում, երբ դադարեցված է; ավտոմատորեն պահում է timer-data.json գործողությունների եւ դուրս գալու վրա

## Արագ սկիզբ

`PreciseTimer.exe` ներբեռնել [Releases](https://github.com/ZTOLH/precise-timer/releases) եւ կրկնակի սեղմեք այն:
Կառուցեք աղբյուրից ՝ օգտագործելով ներկառուցված Windows C # կոմպիլեր (ոչ անհրաժեշտ SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Բնացական ստուգումներ կատարեք. `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (պրներ `ALL_CHECKS_PASSED`):

## Պահանջանքներ

Windows 10 / 11 (32/64-բիթ).NET Framework 4.x- ի հետ (ներառյալ է Windows 10 1803- ի ժամանակ):

## Նշումներ

- Lap տվյալները պահվում են `timer-data.json`- ում exe- ի կողքին. խուսափեք միայն ընթերցման տապակներից, ինչպիսիք են `C:\Program Files`- ը:
- Ժամանակը չի գործի, երբ պատուհանը փակ է. վերաբացը վերականգնում է վերջին անցած ժամանակը դադարեցված վիճակում:

## Պարտավորություն & Վարկ

[MIT](../../../LICENSE) © ZTOLH

---

Ավելի մանրամասն տեղեկություններ, սքրինշոթներ եւ ամբողջական փաստաթղթեր ստանալու համար կարող եք ծանոթանալ [Պարզացված չինական README](../../../README.md)

