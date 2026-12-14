# Produktionsbuild mit Vite erzeugen und prüfen

Vite baut die Vue-App als statische Dateien unter `dist/`. Die lokale Vorschau dient zur Kontrolle des fertigen Builds.

## dependencies.

### Vue-Projektordner

```powershell
Test-Path -LiteralPath 'package.json' -PathType Leaf
```

`True` bestätigt, dass die Projektdatei im aktuellen Ordner liegt. Bei `False` öffne PowerShell im Projektordner oder [lege das TypeScript-Grundprojekt an](vue-composition-typescript.md).

### Build-Skript

```powershell
npm.cmd pkg get scripts.build
```

Die Ausgabe sollte den Build-Befehl zeigen, den das TypeScript-Setup erzeugt hat. Falls er fehlt, prüfe das [TypeScript-Grundprojekt](vue-composition-typescript.md).

### Skript für die lokale Vite-Vorschau

```powershell
npm.cmd pkg get scripts.preview
```

Die erwartete Ausgabe ist `"vite preview"`. Falls der Befehl fehlt, prüfe die Skripte des [TypeScript-Grundprojekts](vue-composition-typescript.md).

### Übungs-API für die lokale Vorschau

```powershell
npm.cmd pkg get scripts.api
```

Die erwartete Ausgabe ist `"node server/tasks.mjs"`. Falls der Befehl fehlt, folge der [Anleitung zur REST-API](vue-rest-crud.md).

### Aufgabenformular für die Browserprüfung

```powershell
Test-Path -LiteralPath 'src/components/TaskForm.vue' -PathType Leaf
```

`True` bestätigt, dass das Formular aus der Beispiel-App vorhanden ist. Bei `False` [ergänze Formular und Listenansicht](vue-listen-und-formulare.md).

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
