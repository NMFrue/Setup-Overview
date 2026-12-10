# Installation und Setup von Vue.js 3 unter Windows

Mit dieser Anleitung erstellst du ein Vue-3-Projekt mit JavaScript und öffnest es lokal im Browser. Du brauchst einen Windows-PC, einen Browser und eine Internetverbindung für die Paketinstallation.

## dependencies.

### Node.js und npm

Öffne das Windows-Startmenü, suche nach **Windows PowerShell** und öffne die App. Führe die beiden Befehle nacheinander aus.

```powershell
node --version
npm.cmd --version
```

Für das aktuelle Vue-Setup muss der erste Befehl eine Node.js-Version aus der Reihe `v22` ab `v22.18.0` oder eine Version ab `v24.12.0` anzeigen. Der zweite Befehl gibt die npm-Version aus, zum Beispiel `10.9.3`. Wenn ein Befehl fehlt oder Node.js zu alt ist, folge zuerst der [Anleitung zur Installation von Node.js und npm](node-js-windows.md). Die Versionsanforderung steht im [offiziellen Vue-Schnellstart](https://vuejs.org/guide/quick-start.html#creating-a-vue-application).

## [nötig] Zielordner prüfen

Führe die folgenden Befehle in dem Ordner aus, der die Vue-Projektdateien aufnehmen soll. Falls PowerShell dort noch nicht geöffnet ist, öffne den Ordner im Datei-Explorer, tippe `powershell` in die Adressleiste und drücke Enter.

```powershell
Get-Location
Get-ChildItem -Force
```

Der erste Befehl zeigt den aktuellen Ordner. Der zweite listet seinen Inhalt einschließlich versteckter Dateien auf.

## [nötig] Vue-3-Projekt erstellen

```powershell
npm.cmd create vue@latest . '--' --default
```

Der Punkt `.` steht für den aktuellen Ordner. Dort legt `create-vue` die Projektdateien direkt ab. `--default` wählt das JavaScript-Grundprojekt ohne Zusatzfunktionen. Wenn npm fragt, ob es `create-vue` installieren darf, gib `y` ein und drücke Enter. Falls `create-vue` nach einem Paketnamen fragt, gib zum Beispiel `vue-basics` ein. Wenn es anbietet, vorhandene Dateien zu löschen, brich mit `Strg+C` ab, um sie zu behalten. [Dokumentation zu create-vue](https://github.com/vuejs/create-vue#usage)

## [nötig] Pakete installieren und Vue-Version prüfen

```powershell
npm.cmd install
npm.cmd ls vue --depth=0
```

Sobald `create-vue` fertig ist, installierst du mit `npm.cmd install` die Pakete im selben Ordner. Die letzte Ausgabe zeigt die installierte Vue-Version, zum Beispiel `vue@3.5.47`.

## [nötig] Entwicklungsserver starten und Seite öffnen

```powershell
npm.cmd run dev
```

Kopiere die Adresse aus der Zeile `Local` in die Adressleiste des Browsers. Meist ist sie `http://localhost:5173/`. Die Vue-Startseite sollte erscheinen. Lass PowerShell geöffnet, solange du die Seite benutzt. Zum Beenden des Servers drücke im PowerShell-Fenster `Strg+C`.
