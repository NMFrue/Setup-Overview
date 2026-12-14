# Git unter Windows einrichten und den Projektverlauf festhalten

Lege einen ersten Commit für das lauffähige Grundprojekt an. Halte weitere Änderungen nach jeweils einem abgeschlossenen Kapitel fest.

## dependencies.

### Vue-Projektordner

```powershell
Test-Path -LiteralPath 'package.json' -PathType Leaf
```

`True` bestätigt, dass die Projektdatei im aktuellen Ordner liegt. Bei `False` öffne PowerShell im Projektordner oder [lege ein Vue-Grundprojekt mit TypeScript an](vue-js-3-windows.md#nötig-vue-3-projekt-erstellen-grundprojekt).

### Vue-App

```powershell
Test-Path -LiteralPath 'src/App.vue' -PathType Leaf
```

`True` bestätigt, dass die App-Komponente vorhanden ist. Bei `False` folge dem Schritt [App mit der Aufgabenseite verbinden](vue-aufgabenliste-grundlage.md#nötig-app-mit-der-aufgabenseite-verbinden).

### Git

```powershell
git --version
```

Wenn eine Versionsnummer erscheint, steige bei der Einrichtung des Repositorys ein. Wenn PowerShell Git nicht findet, folge dem [Installationsschritt für Git for Windows](#skippable-git-for-windows-installieren).

## [skippable] Git for Windows installieren

```powershell
Start-Process 'https://git-scm.com/install/windows'
```

Lade den Standalone-Installer für `x64` oder `ARM64` herunter und öffne ihn. Im Assistenten wählst du bei der PATH-Frage **Git from the command line and also from 3rd-party software**. Öffne danach eine neue PowerShell im Projektordner und wiederhole `git --version`. [Offizielle Git-Installation für Windows](https://git-scm.com/install/windows)

## [nötig] Repository einrichten und Stammordner prüfen

```powershell
if (!(Test-Path -LiteralPath '.git')) {
    git init -b main
}
git rev-parse --show-toplevel
```

Der ausgegebene Stammordner sollte dein Projektordner sein. Kläre zuerst, in welchem Repository du bist, falls Git einen anderen Ordner ausgibt.

## [nötig] Autor für dieses Repository einrichten

```powershell
git config --local user.name (Read-Host 'Name für die Git-Commits')
git config --local user.email (Read-Host 'E-Mail-Adresse für die Git-Commits')
```

Gib bei jeder Rückfrage den gewünschten Wert ein und drücke Enter. Name und E-Mail stehen in den Commits und gelten für dieses Repository.

## [nötig] Regeln für erzeugte Dateien ergänzen

Datei: `/.gitignore`

Ergänze fehlende Zeilen aus diesem Block in der vom Vue-Setup angelegten Datei.

```gitignore
node_modules/
dist/
*.local
.vitest/
playwright-report/
test-results/
```

Versioniere Quellcode, Konfiguration und `package-lock.json`. Git lässt installierte Pakete, Builds, lokale Einstellungen und Testberichte anhand dieser Regeln außen vor.

## [nötig] Dateien für den ersten Commit vormerken und prüfen

```powershell
git status --short
git add -- .
git diff --cached --stat
```

Prüfe die Liste der vorgemerkten Dateien. Sie sollte zum Grundprojekt gehören und `package-lock.json` enthalten. Bei einer versehentlich vorgemerkten Datei kannst du in einem neuen Repository mit `git rm --cached -- <Dateipfad>` nur die Vormerkung entfernen.

## [nötig] Geprüften Stand speichern

```powershell
git commit -m 'Vue-Grundprojekt mit TypeScript einrichten'
git log -1 --oneline
```

Git zeigt den ersten Commit mit kurzer ID und Nachricht an. [Änderungen in Git erfassen](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository)

## [nötig] Nach jedem abgeschlossenen Kapitel einen Commit festhalten

```powershell
git status --short
git add -- .
git diff --cached --stat
git diff --cached --check
```

Führe diese Befehle nach dem jeweiligen Funktionstest aus. Prüfe, welche Dateien und Änderungen für den Commit vorgemerkt sind.

## [nötig] Den jeweiligen Zwischenstand speichern

Die Beispielnachricht passt nach dem Router-Kapitel. Passe sie vor dem Ausführen an die vorgemerkten Änderungen an.

```powershell
git commit -m 'Navigation mit Vue Router einrichten'
```

Speichere größere Zwischenstände in eigenen Commits, etwa die REST-Anbindung, die Listenfunktionen und die Tests.

## [nötig] Verlauf am Ende kontrollieren

```powershell
git log --oneline --graph
git status --short
```

Der Verlauf sollte die abgeschlossenen Schritte in verständlichen Commits zeigen. Eine leere Ausgabe bei `git status --short` bedeutet, dass der Arbeitsbaum sauber ist. Als Nächstes folgt die [Navigation mit Vue Router](vue-router.md).
