[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Windows-ի համար մեկ ֆայլով շարժական, զրոյական կախվածության միլիվայրկյան վայրկյանաչափ: 11 ԿԲ ծավալով exe-ն աշխատում է կրկնակի սեղմումով և անհրաժեշտ է միայն ներկառուցված.NET Framework 4.x:

## Մատնտեսական հատկանիշներ

- Միլվայրկյանական էկրան (HH:MM:SS.mmmm) սնուցվում է վայրկյանաչափով / QueryPerformanceCounter-ով, թարմացվում է յուրաքանչյուր 8 ms
- Սկսել / Դադար / Վերսկսել առանց կուտակված ժամանակի կորստի
- Շրջանակի ձայնագրություն, որը ցույց է տալիս թե՛ բաժանման ժամանակը, թե՛ ընդհանուր ժամանակը, ամենավերջին շրջանը
- Վերականգնել ընդմիջման ժամանակ; ավտոմատ պահում է timer-data.json-ում գործողությունների և ելքի վրա

## Արագ սկիզբ

Ներբեռնեք `PreciseTimer.exe`-ը [Releases] (https://github.com/ZTOLH/precise-timer/releases)-ից և կրկնակի սեղմեք դրա վրա:
Կառուցեք աղբյուրից՝ օգտագործելով ներկառուցված Windows C# կոմպիլյատորը (SDK չի պահանջվում).
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Կատարեք վարքագծային ստուգումներ՝ `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (տպում է `ALL_CHECKS_PASSED`):

## Պահանջանքներ

Windows 10 / 11 (32/64-բիթ).NET Framework 4.x-ով (ներառված է Windows 10 1803-ից):

## Նշումներ

- Լապի տվյալները պահվում են `timer-data.json`-ում exe-ի կողքին; խուսափել միայն կարդալու թղթապանակներից, ինչպիսին է `C:\Program Files`-ը:
- Ժամացույցը չի աշխատում, երբ պատուհանը փակ է. վերաբացումը վերականգնում է վերջին անցած ժամանակը դադարեցված վիճակում:

## Պարտավորություն & Վարկ

[MIT](../../../LICENSE) © ZTOLH

---

Ավելի մանրամասն տեղեկություններ, սքրինշոթներ եւ ամբողջական փաստաթղթեր ստանալու համար կարող եք ծանոթանալ [Պարզացված չինական README](../../../README.md)

