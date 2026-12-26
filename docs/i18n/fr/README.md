[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · **Français** · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer — chronomètre à la milliseconde

Un chronomètre millisecondé pour Windows, mono-fichier, portable et sans dépendance. L'exécutable de 11 Ko se lance par double-clic et ne nécessite que le .NET Framework 4.x intégré au système.

## Fonctionnalités principales

- Affichage à la milliseconde (HH:MM:SS.mmm) basé sur Stopwatch, rafraîchi toutes les 8 ms
- Démarrer / Pause / Reprendre sans perdre le temps accumulé
- Tours affichant à la fois le temps intermédiaire et le total, le plus récent en haut
- Réinitialisation pendant la pause ; sauvegarde automatique dans timer-data.json

## Démarrage rapide

Téléchargez `PreciseTimer.exe` depuis [Releases](https://github.com/ZTOLH/precise-timer/releases) et double-cliquez.
Compiler depuis les sources avec le compilateur C# fourni par Windows (aucun SDK) :
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Vérification fonctionnelle : `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (`ALL_CHECKS_PASSED`).

## Prérequis

Windows 10 / 11 (32/64 bits) avec .NET Framework 4.x (inclus depuis Windows 10 1803).

## Notes

- Les données sont enregistrées dans `timer-data.json` à côté de l'exe ; évitez les dossiers non inscriptibles comme `C:\Program Files`.
- Le chronomètre ne tourne pas lorsque la fenêtre est fermée ; à la réouverture, il reprend en pause.

## Licence et crédits

[MIT](../../../LICENSE) © ZTOLH

---

Pour tous les détails, captures et notes techniques, voir [Documentation complète en chinois](../../../README.md)
