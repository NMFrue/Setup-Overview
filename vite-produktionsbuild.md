# Produktionsbuild mit Vite erzeugen und prüfen

Vite baut die Vue-App als statische Dateien unter `dist/`. Die lokale Vorschau dient zur Kontrolle des fertigen Builds.

## dependencies.

### Vue-Projektordner

```powershell
Test-Path -LiteralPath 'package.json' -PathType Leaf
```

`True` bestätigt, dass die Projektdatei im aktuellen Ordner liegt. Bei `False` öffne PowerShell im Projektordner oder [lege ein Vue-Grundprojekt mit Vite an](vue-js-3-windows.md).

### Build-Skript

```powershell
npm.cmd pkg get scripts.build
```

Die Ausgabe sollte das Build-Skript zeigen, zum Beispiel `vite build`. Falls er fehlt, prüfe das [Vue-Grundprojekt](vue-js-3-windows.md).

## [skippable] Abhängigkeiten aus dem Lockfile installieren

```powershell
npm.cmd ci
```

Führe diesen Schritt aus, wenn du das Projekt frisch ausgecheckt hast oder die Installation nach dem Stand in `package-lock.json` neu aufsetzen möchtest. `npm ci` richtet `node_modules` aus dem Lockfile neu ein. [npm ci](https://docs.npmjs.com/cli/commands/npm-ci/)

## [nötig] Produktionsbuild erzeugen #build

```powershell
npm.cmd run build
```

Das Build-Skript ruft `vite build` auf. In einem Vue-Grundprojekt mit TypeScript führt es zusätzlich den Typcheck aus. Vite legt `dist/index.html` und die gebündelten Dateien an. Fahre erst nach einem erfolgreichen Build mit der Prüfung und Vorschau fort. [Vite-Build](https://vite.dev/guide/build)

## [nötig] Build-Dateien prüfen

```powershell
Test-Path -LiteralPath 'dist/index.html' -PathType Leaf
Get-ChildItem -LiteralPath 'dist/assets'
```

`True` bestätigt den HTML-Einstiegspunkt. In `dist/assets` sollte mindestens das JavaScript-Bundle liegen. Mit SCSS enthält der Ordner auch die erzeugten CSS-Dateien.

## [skippable] Skript für die lokale Vite-Vorschau prüfen #vorschau

```powershell
npm.cmd pkg get scripts.preview
```

Führe diesen Schritt aus, wenn du den fertigen Build im Browser sehen möchtest. Die erwartete Ausgabe ist `"vite preview"`. Falls das Skript fehlt, prüfe die Skripte des [Vue-Grundprojekts](vue-js-3-windows.md).

## [depends on #vorschau] Produktionsbuild im Browser aufrufen

```powershell
npm.cmd run preview
```

Rufe die Adresse aus `Local` im Browser auf. `vite preview` zeigt den vorhandenen Build lokal an. Für die [Aufgabenlisten-Übung mit REST-API](vue-aufgabenliste-build.md) startest du zusätzlich deren Backend. [Statische Bereitstellung mit Vite](https://vite.dev/guide/static-deploy.html)
