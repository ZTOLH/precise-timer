[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · **Português** · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# PreciseTimer — cronômetro de milissegundos

Um cronômetro de milissegundos para Windows em arquivo único, portátil e sem dependências. O exe de 11 KB abre com dois cliques e precisa apenas do .NET Framework 4.x já incluído no sistema.

## Recursos principais

- Exibição em milissegundos (HH:MM:SS.mmm) via Stopwatch de alta precisão, atualizada a cada 8 ms
- Iniciar / Pausar / Retomar sem perder o tempo acumulado
- Voltas com tempo parcial e total; a mais recente aparece no topo
- Reiniciar enquanto pausado; salvamento automático em timer-data.json

## Início rápido

Baixe `PreciseTimer.exe` em [Releases](https://github.com/ZTOLH/precise-timer/releases) e dê dois cliques.
Compilar do código com o compilador C# embutido do Windows (sem SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Validação comportamental: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (exibe `ALL_CHECKS_PASSED`).

## Requisitos

Windows 10 / 11 (32/64 bits) com .NET Framework 4.x (incluído desde o Windows 10 1803).

## Observações

- Os dados ficam em `timer-data.json` ao lado do exe; evite pastas sem permissão de escrita como `C:\Program Files`.
- O tempo não corre com a janela fechada; ao reabrir, o estado é restaurado pausado.

## Licença e créditos

[MIT](LICENSE) © ZTOLH

---

Para detalhes completos, capturas de tela e notas técnicas, consulte [Documentação completa em chinês](README.md)
