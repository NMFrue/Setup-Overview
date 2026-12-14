# Installation und Setup von Vue.js 3 unter Windows

Mit dieser Anleitung erstellst du ein Vue-3-Projekt mit JavaScript und öffnest es lokal im Browser. Du brauchst einen Windows-PC, einen Browser und eine Internetverbindung für die Paketinstallation.

## dependencies.

### Node.js

Öffne das Windows-Startmenü, suche nach **Windows PowerShell** und öffne die App.

```powershell
node --version
```

Für das aktuelle Vue-Setup muss der Befehl eine Node.js-Version aus der Reihe `v22` ab `v22.18.0` oder eine Version ab `v24.12.0` anzeigen. Wenn der Befehl fehlt oder Node.js zu alt ist, folge der [Node.js-Anleitung](node-js-windows.md). [Versionsanforderung von Vue](https://vuejs.org/guide/quick-start.html#creating-a-vue-application)

### npm

```powershell
npm.cmd --version
```

Eine Ausgabe wie `10.9.3` bestätigt, dass npm verfügbar ist. Wenn der Befehl fehlt, folge der [Anleitung zur Installation von npm mit Node.js](node-js-windows.md).

## [nötig] Zielordner prüfen #zielordner

Führe die folgenden Befehle in dem Ordner aus, der die Vue-Projektdateien aufnehmen soll. Falls PowerShell dort noch nicht geöffnet ist, öffne den Ordner im Datei-Explorer, tippe `powershell` in die Adressleiste und drücke Enter.

```powershell
Get-Location
Get-ChildItem -Force
```

Der erste Befehl zeigt den aktuellen Ordner. Der zweite listet seinen Inhalt einschließlich versteckter Dateien auf.

## [nötig] Vue-3-Projekt erstellen #grundprojekt

```powershell
npm.cmd create vue@latest . '--' --default
```

Der Punkt `.` steht für den aktuellen Ordner. Dort legt `create-vue` die Projektdateien direkt ab. `--default` wählt das JavaScript-Grundprojekt ohne Zusatzfunktionen. Wenn npm fragt, ob es `create-vue` installieren darf, gib `y` ein und drücke Enter. Falls `create-vue` nach einem Paketnamen fragt, gib zum Beispiel `vue-basics` ein. Wenn es anbietet, vorhandene Dateien zu löschen, brich mit `Strg+C` ab, um sie zu behalten. [Dokumentation zu create-vue](https://github.com/vuejs/create-vue#usage)

Wenn der Download scheitert, prüfe zuerst [npm-Registry und Cache-Zugriff](vue-composition-typescript.md#skippable-registry-verbindung-bei-einem-downloadfehler-prüfen).

## [nötig] Projektdateien prüfen

```powershell
Get-Location
Test-Path -LiteralPath 'package.json', 'src/main.js' -PathType Leaf
```

Die Pfadangabe sollte den gewünschten Projektordner zeigen. Zwei Zeilen mit `True` bestätigen, dass `package.json` und `src/main.js` vorhanden sind.

- Zeigt PowerShell einen anderen Ordner, springe zurück zu [Zielordner prüfen](#nötig-zielordner-prüfen-zielordner).
- Zeigt PowerShell den richtigen, leeren Ordner, springe zurück zu [Vue-3-Projekt erstellen](#nötig-vue-3-projekt-erstellen-grundprojekt). Wenn npm beim Erstellen einen Downloadfehler gemeldet hat, prüfe zuerst [npm-Registry und Cache-Zugriff](vue-composition-typescript.md#skippable-registry-verbindung-bei-einem-downloadfehler-prüfen).
- Liegen bereits Dateien im Ordner und das JavaScript-Gerüst fehlt, springe zu [Zielordner prüfen](#nötig-zielordner-prüfen-zielordner). Wähle für eine Neuerstellung einen leeren Ordner und wiederhole anschließend diese Prüfung.

## [nötig] Pakete installieren

```powershell
npm.cmd install
```

Warte, bis die PowerShell-Eingabeaufforderung wieder erscheint. Fahre nach einer erfolgreichen Installation mit der Versionsprüfung fort.

## [nötig] Vue-Version prüfen

```powershell
npm.cmd ls vue --depth=0
```

Ein Eintrag `vue@3.…` bestätigt, dass Vue 3 im Projekt installiert ist.

## [nötig] Entwicklungsserver starten und Seite öffnen

```powershell
npm.cmd run dev
```

Kopiere die Adresse aus der Zeile `Local` in die Adressleiste des Browsers. Meist ist sie `http://localhost:5173/`. Die Vue-Startseite sollte erscheinen. Lass PowerShell geöffnet, solange du die Seite benutzt. Zum Beenden des Servers drücke im PowerShell-Fenster `Strg+C`.
