[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · **Português** · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

[MIT](../../../LICENSE) © ZTOLH

---

Para detalhes completos, capturas de tela e notas técnicas, consulte [Documentação completa em chinês](../../../README.md)
