# Playwright mit Chromium einrichten

Richte Playwright als Testwerkzeug für Browserabläufe ein.

## dependencies.

### npm-Projektordner

```powershell
Test-Path -LiteralPath 'package.json' -PathType Leaf
```

`True` bestätigt, dass die Projektdatei im aktuellen Ordner liegt. Bei `False` öffne PowerShell im Projektordner. Wenn du noch kein Vue-Projekt hast, [richte eines ein](vue-js-3-windows.md).

## [nötig] Playwright installieren #playwright-installieren

```powershell
npm.cmd install --save-dev @playwright/test
```

Bei einem Downloadfehler prüfe [npm-Registry und Cache-Zugriff](vue-js-3-windows.md#skippable-registry-verbindung-bei-einem-downloadfehler-prüfen).

## [nötig] Installiertes Paket prüfen

```powershell
npm.cmd ls @playwright/test --depth=0
```

Ein Eintrag `@playwright/test@…` bestätigt die Installation. Falls er fehlt, springe zu [Playwright installieren](#nötig-playwright-installieren-playwright-installieren).

## [nötig] Chromium für Playwright herunterladen #chromium

```powershell
npx.cmd playwright install chromium
```

Warte, bis der Download erfolgreich beendet ist. Falls er scheitert, behebe die gemeldete Ursache und wiederhole diesen Befehl. [Playwright-Dokumentation](https://playwright.dev/docs/intro)

## [nötig] E2E-Testskript anlegen

```powershell
npm.cmd pkg set 'scripts.test:e2e=playwright test'
```

Das Skript startet die vorhandenen Playwright-Tests. Einen Browserablauf mit eigenen Testservern zeigt das [Browsertest-Kapitel der Aufgabenliste](vue-aufgabenliste-e2e.md).
