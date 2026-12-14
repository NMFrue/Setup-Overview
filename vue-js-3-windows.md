# Installation und Setup von Vue.js 3 unter Windows

Mit dieser Anleitung erstellst du ein Vue-3-Projekt mit JavaScript oder TypeScript und öffnest die mitgelieferte Startseite im Browser. Du brauchst einen Windows-PC, einen Browser und eine Internetverbindung für die Paketinstallation.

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

Für JavaScript verwende den Befehl wie gezeigt. Für TypeScript ersetze vor dem Ausführen `--default` durch `--typescript`.

```powershell
npm.cmd create vue@latest . '--' --default
```

Der Punkt `.` steht für den aktuellen Ordner. Dort legt `create-vue` das gewählte Grundprojekt ab. Wenn npm fragt, ob es `create-vue` installieren darf, gib `y` ein und drücke Enter. Falls es nach einem Paketnamen fragt, gib zum Beispiel `vue-basics` ein. Falls der Assistent weitere optionale Funktionen anbietet, lasse sie für das Grundprojekt weg. Brich eine Nachfrage zum Löschen vorhandener Dateien mit `Strg+C` ab. [Dokumentation zu create-vue](https://github.com/vuejs/create-vue#usage)

Während des Downloads kann npm eine Weile ohne Ausgabe bleiben. Wenn nach etwa zwei Minuten weder eine Ausgabe noch eine Rückfrage erscheint, brich mit `Strg+C` ab und prüfe die [Registry-Verbindung](#skippable-registry-verbindung-bei-einem-downloadfehler-prüfen). Bei erfolgreicher Erstellung springe direkt zu [Projektdateien prüfen](#nötig-projektdateien-prüfen-projektdateien).

## [skippable] Registry-Verbindung bei einem Downloadfehler prüfen

Führe diesen Schritt aus, wenn der Download ohne Ausgabe hängt oder npm einen Fehler für `registry.npmjs.org` meldet, zum Beispiel `EACCES` für die Anfrage an `create-vue`.

```powershell
npm.cmd ping --fetch-retries=0 --fetch-timeout=10000
```

`PONG` zeigt, dass npm die Registry erreicht. Schlägt die Prüfung fehl, setze die Projekterstellung aus und wiederhole den Download, sobald die Registry erreichbar ist. Meldet npm zusätzlich ein Problem beim Schreiben der lokalen Logdatei, kannst du unabhängig davon den Cache im nächsten Schritt prüfen.

## [skippable] Lokalen npm-Cache bei einem Zugriffsfehler prüfen

Führe diesen Schritt aus, wenn npm meldet, dass es eine Logdatei im lokalen Cache nicht schreiben konnte.

```powershell
$npmCache = npm.cmd config get cache
$npmCache
Get-Acl -LiteralPath $npmCache -ErrorAction Stop
```

Der ausgegebene Pfad ist der npm-Cache. `Get-Acl` zeigt die Zugriffsregeln für diesen Ordner. Halte an, wenn PowerShell dabei einen Berechtigungsfehler meldet, etwa „Zugriff verweigert“ oder `UnauthorizedAccessException`. Falls die Regeln angezeigt werden, kannst du unter **Eigenschaften → Sicherheit** im Datei-Explorer die Schreibrechte deines Windows-Kontos überprüfen.

Wenn npm beide Probleme meldet, führe beide Prüfungen aus. Für den nächsten Versuch muss `npm.cmd ping` mit `PONG` antworten und dein Windows-Konto den Cache beschreiben können. Falls du die Zugriffsrechte auf einem verwalteten PC nicht selbst prüfen kannst, wende dich damit an den IT-Support.

## [nötig] Projektdateien prüfen #projektdateien

```powershell
Get-Location
Test-Path -LiteralPath 'package.json', 'src/App.vue' -PathType Leaf
```

Die Pfadangabe sollte den gewünschten Projektordner zeigen. Zwei Zeilen mit `True` bestätigen, dass `package.json` und `src/App.vue` vorhanden sind. Diese Dateien gehören zu beiden Projektvarianten.

- Zeigt PowerShell einen anderen Ordner, springe zurück zu [Zielordner prüfen](#nötig-zielordner-prüfen-zielordner).
- Zeigt PowerShell den richtigen, leeren Ordner, springe zurück zu [Vue-3-Projekt erstellen](#nötig-vue-3-projekt-erstellen-grundprojekt). Wenn npm beim Erstellen einen Downloadfehler gemeldet hat, prüfe zuerst [npm-Registry und Cache-Zugriff](#skippable-registry-verbindung-bei-einem-downloadfehler-prüfen).
- Liegen bereits Dateien im Ordner und das Vue-Grundprojekt fehlt, springe zu [Zielordner prüfen](#nötig-zielordner-prüfen-zielordner). Wähle für eine Neuerstellung einen leeren Ordner und wiederhole anschließend diese Prüfung.

## [nötig] Pakete installieren #pakete

```powershell
npm.cmd install
```

Warte, bis die PowerShell-Eingabeaufforderung wieder erscheint. Fahre nach einer erfolgreichen Installation mit der Versionsprüfung fort. Meldet npm einen Downloadfehler, prüfe [npm-Registry und Cache-Zugriff](#skippable-registry-verbindung-bei-einem-downloadfehler-prüfen) und wiederhole diesen Schritt.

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

Wenn du die TypeScript-Variante gewählt hast, kannst du anschließend [TypeScript prüfen](vue-composition-typescript.md).
