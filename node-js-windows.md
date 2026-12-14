# Installation und Setup von Node.js und npm unter Windows

Node.js führt die Werkzeuge aus, mit denen du ein Vue-3-Projekt erstellst und lokal startest. Der Windows-Installer liefert npm mit. npm lädt die Pakete für dein Projekt.

## dependencies.

Du brauchst einen Windows-PC, einen Browser, eine Internetverbindung und die Berechtigung, Programme zu installieren.

## [nötig] Offiziellen Node.js-Installer herunterladen und ausführen

Öffne das Windows-Startmenü, suche nach **Windows PowerShell** und öffne die App.

```powershell
Start-Process 'https://nodejs.org/en/download'
```

Der Befehl öffnet die Downloadseite. Wähle die aktuelle **LTS**-Version und lade den **Windows Installer (.msi)** für deinen Systemtyp herunter. Den Systemtyp findest du unter **Einstellungen → System → Info**. Wähle `x64` für einen x64-Prozessor oder `ARM64` für einen ARM-Prozessor. [Offizielle Downloadseite von Node.js](https://nodejs.org/en/download)

Öffne die heruntergeladene `.msi`-Datei im Browser oder im Datei-Explorer. Bestätige die Lizenzbedingungen und behalte im Assistenten die Standardoptionen bei, einschließlich **npm package manager** und **Add to PATH**. Lass das zusätzliche Kontrollkästchen für Werkzeuge zum Bauen nativer Module leer. Klicke auf **Install**, bestätige gegebenenfalls die Windows-Abfrage und schließe den Assistenten mit **Finish** ab.

## [nötig] Installation in einer neuen PowerShell prüfen

Schließe alle geöffneten PowerShell-Fenster und öffne **Windows PowerShell** erneut über das Startmenü. Das neue Fenster übernimmt den von der Installation ergänzten `PATH`.

```powershell
node --version
npm.cmd --version
```

Der erste Befehl zeigt die Node.js-Version mit einem `v` am Anfang an. Der zweite zeigt die npm-Version als Zahl an. `npm.cmd` ruft unter Windows direkt den npm-Starter für die Eingabeaufforderung auf und funktioniert auch in PowerShell mit der üblichen Skriptrichtlinie.

Falls einer der Befehle in der neuen PowerShell fehlt, prüfe im Windows-Installer die Optionen **npm package manager** und **Add to PATH**. Wiederhole die Prüfung danach in einer weiteren neu geöffneten PowerShell.

Sobald beide Befehle eine Version ausgeben, fahre mit der [Vue.js-3-Anleitung](vue-js-3-windows.md) fort.
