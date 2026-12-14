# Vitest installieren

Richte Vitest als Testwerkzeug für dein Projekt ein.

## dependencies.

### npm-Projektordner

```powershell
Test-Path -LiteralPath 'package.json' -PathType Leaf
```

`True` bestätigt, dass die Projektdatei im aktuellen Ordner liegt. Bei `False` öffne PowerShell im Projektordner. Wenn du noch kein Vue-Projekt hast, [richte eines ein](vue-js-3-windows.md).

## [nötig] Vitest installieren #vitest-installieren

```powershell
npm.cmd install --save-dev vitest
```

Bei einem Downloadfehler prüfe [npm-Registry und Cache-Zugriff](vue-js-3-windows.md#skippable-registry-verbindung-bei-einem-downloadfehler-prüfen). [Vitest-Dokumentation](https://vitest.dev/guide/)

## [nötig] Installiertes Paket prüfen

```powershell
npm.cmd ls vitest --depth=0
```

Ein Eintrag `vitest@…` bestätigt die Installation. Falls er fehlt, springe zu [Vitest installieren](#nötig-vitest-installieren-vitest-installieren).

## [nötig] Unit-Test-Skript anlegen

```powershell
npm.cmd pkg set 'scripts.test:unit=vitest run'
```

Das Skript führt die vorhandenen Tests einmal aus. Wie du eigene Tests anlegst, zeigt das [Übungskapitel für die Aufgabenliste](vue-tests.md).
