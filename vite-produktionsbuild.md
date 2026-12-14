# Produktionsbuild mit Vite erzeugen und prüfen

Vite baut die Vue-App als statische Dateien unter `dist/`. Die lokale Vorschau dient zur Kontrolle des fertigen Builds.

## dependencies.

### Vue-Projekt und Übungs-API

```powershell
npm.cmd pkg get scripts.build scripts.preview scripts.api
Test-Path -LiteralPath 'src/components/TaskForm.vue' -PathType Leaf
```

`scripts.build`, `scripts.preview` und `scripts.api` sollten einen Befehl enthalten. `Test-Path` sollte `True` ausgeben. Fehlt `build` oder `preview`, prüfe das [TypeScript-Grundprojekt](vue-composition-typescript.md). Fehlt `api`, folge der [REST-Anleitung](vue-rest-crud.md). Bei fehlendem Formular folge der [Anleitung für Formulare und Listen](vue-listen-und-formulare.md).

## [skippable] Abhängigkeiten aus dem Lockfile installieren

```powershell
npm.cmd ci
```

Führe diesen Schritt aus, wenn du das Projekt frisch ausgecheckt hast oder die Installation nach dem Stand in `package-lock.json` neu aufsetzen möchtest. `npm ci` richtet `node_modules` aus dem Lockfile neu ein. [npm ci](https://docs.npmjs.com/cli/commands/npm-ci/)

## [nötig] Produktionsbuild erzeugen

```powershell
npm.cmd run build
```

Das vom TypeScript-Setup erzeugte Build-Skript prüft die Typen und führt `vite build` aus. Vite legt `dist/index.html` und die gebündelten Dateien an. Fahre erst nach einem erfolgreichen Build mit der Prüfung und Vorschau fort. [Vite-Build](https://vite.dev/guide/build)

## [nötig] Build-Dateien prüfen

```powershell
Test-Path -LiteralPath 'dist/index.html' -PathType Leaf
Get-ChildItem -LiteralPath 'dist/assets'
```

`True` bestätigt den HTML-Einstiegspunkt. In `dist/assets` sollte mindestens das JavaScript-Bundle liegen. Mit SCSS enthält der Ordner auch die erzeugten CSS-Dateien.

## [nötig] Übungs-API für die Vorschau starten

Falls die API bereits auf Port `3001` läuft, verwende diesen Prozess weiter. Andernfalls starte ihn mit folgendem Befehl.

```powershell
npm.cmd run api
```

Warte auf `Aufgaben-API auf http://127.0.0.1:3001/api/tasks` und lass das Fenster geöffnet.

## [nötig] Produktionsbuild im Browser aufrufen

Führe folgenden Befehl in einer zweiten PowerShell im Projektordner aus.

```powershell
npm.cmd run preview
```

Rufe die Adresse aus `Local` im Browser auf. Die Aufgabenseite sollte Daten von der laufenden API laden. Gib anschließend `/info` hinter der Basisadresse ein und prüfe, ob direkt die Info-Seite erscheint. Die Vorschau übernimmt standardmäßig den API-Proxy aus `server.proxy`. [Vite-Vorschau](https://vite.dev/config/preview-options#preview-proxy)

Für eine spätere Bereitstellung liefert ein Webserver den Inhalt von `dist/` aus. Er muss `/api/*` an ein Backend weiterleiten und direkte Aufrufe von App-Routen wie `/info` auf `index.html` zurückfallen lassen. `vite preview` ist für die lokale Vorschau vorgesehen. [Statische Bereitstellung mit Vite](https://vite.dev/guide/static-deploy.html), [Vue Router im HTML5-Modus](https://router.vuejs.org/guide/essentials/history-mode.html)
