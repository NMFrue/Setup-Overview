In Diesem Reop sind schrit für schritt Anleitungen enthalten, um eine Technologie oder ein tool zu installieren und in betrieb zu nehmen.

## Nötiges Schema der Anleitungen

Alle Anleitungen müssen diesem Schema folgen.

### Definition des Inhalts

````markdown

# Installation und Setup von Vue.js

Um Vue.js zu installieren und betriebsbereit einzurichten, müssen folgende Schritte ausgeführt werden.


## dependencies.

Prüfe die Voraussetzungen von oben nach unten. Fehlt etwas, folge zuerst der verlinkten Anleitung und wiederhole die betreffende Prüfung.

### Node.js

```powershell
node --version
```

Die Ausgabe zeigt die Node.js-Version. Fehlt der Befehl oder ist die Version zu alt, folge der [Anleitung für Node.js](node-js-windows.md).

### npm

```powershell
npm.cmd --version
```

Die Ausgabe zeigt die npm-Version. Wenn der Befehl fehlt, folge der [Anleitung zur npm-Installation](node-js-windows.md).

````

Gib jeder Voraussetzung einen eigenen Unterabschnitt mit einem Prüfbefehl. Schreibe direkt darunter, woran man den Erfolg erkennt und welcher Schritt bei einer fehlenden Voraussetzung folgt.

Eine Installationsanleitung endet beim lauffähigen Grundprojekt. Projektspezifische Dateien gehören in ein eigenes Übungskapitel.

Unter `dependencies.` einer Installationsanleitung stehen nur Voraussetzungen für das Werkzeug. Benötigt ein Beispiel bestimmte Seiten, Komponenten oder eine API, prüfe sie im zugehörigen Übungskapitel. Wird etwas erst für die Browserprüfung gebraucht, nenne es bei diesem Schritt.

Die Schritte Selber müssen auf eine dieser Arten definiert werden

**Comandozeilenbefehle:**

````markdown

## [nötig] <Erklährung des Schritts als überschrift> #tag-für-überschrift-wenn-darauf-verwiesen-werden-muss

```powershell
<command für powershell zum einrichten>
```

<kurze erkährung des commands. Dieser erklährung sollte sich kurz halten>

````

**Code Änderungen:**

````markdown

## [nötig] <Erklährung des Schritts als überschrift> #tag-für-überschrift-wenn-darauf-verwiesen-werden-muss

Datei: /dateipfad/im/projekt/datei.json

```json
<Hier kommt der abschnitt mit einer code änderung rein mit etwas code vor und hinter der änderung>
 "scripts": {
     "dev": "vite",
    "build": "run-p type-check \"build-only {@}\" --",
    "preview": "vite preview", <-- Markierung der änderung. Beschreibung und nutzen.
    "build-only": "vite build",
    "type-check": "vue-tsc --build"
  },
```

<kurze Erklährung der nötigen Änderung>

**Beispiel** 

Datei: /dateipfad/im/projekt/datei.json

```js
<hier kommt der Beispiel code rein>
```

<Erklährung des beispiels und nutzen>


````


in den Eckigen Klammern soll die notwendigkeit stehen.
Diese Stati sind möglich:
    - "nötig" für auf jedenfall auszuführende befehle
    - "skippable"
    - "depends on #tag-zur-abhüngigen-installation" für sachen, die ein skippable brauchen



## reihenfolge

Es ist wichtig, das die Befehle von oben nach unten ausgeführt werden können. Wenn etwas ausgelassen werden kann, dann müssen die nötigen befehle trozdem funktionieren.

Schreibe bei fehlgeschlagenen Prüfungen direkt dazu, zu welchem Schritt man zurückspringt. Markiere die Zielüberschrift mit einem Tag wie `#zielordner` und verlinke sie. Wenn mehrere Ursachen unterschiedliche Rücksprünge erfordern, gib sie einzeln an.



## Anleitungen

- [Vue.js 3 unter Windows mit JavaScript oder TypeScript einrichten](vue-js-3-windows.md)
- [Vue-Ordnerstruktur anlegen](vue-ordnerstruktur.md)
- [TypeScript in einem Vue-Projekt prüfen](vue-composition-typescript.md)
- [Git für Windows und einen lokalen Projektverlauf einrichten](git-projektverlauf.md)
- [Vue Router installieren](vue-router.md)
- [Pinia installieren](vue-pinia.md)
- [Sass für SCSS in Vite installieren](vue-scss.md)
- [Vitest installieren](vitest.md)
- [Playwright mit Chromium einrichten](playwright.md)
- [Produktionsbuild mit Vite erzeugen](vite-produktionsbuild.md)
- CICD Installation und einrichtung

### Vue-3-Übungsprojekt mit Aufgabenliste

Lege zuerst ein Vue-Grundprojekt mit der Variante `--typescript` an, wie in der [Vue-Installation](vue-js-3-windows.md) beschrieben. Arbeite dann die folgenden Kapitel in Reihenfolge ab. Führe die PowerShell-Befehle einzeln im Projektordner aus. Wenn ein Befehl scheitert, kläre die Ursache vor dem nächsten. Dateipfade wie `/src/App.vue` beginnen am Projektordner. Bei einem Paketdownloadfehler hilft die [Prüfung der npm-Registry und des lokalen Caches](vue-js-3-windows.md#skippable-registry-verbindung-bei-einem-downloadfehler-prüfen).

1. [Eine Aufgabenseite mit Composition API und TypeScript bauen](vue-aufgabenliste-grundlage.md)
2. [Git einrichten und den Projektverlauf in Commits festhalten](git-projektverlauf.md)
3. [Navigation für die Aufgabenliste einrichten](vue-aufgabenliste-routing.md)
4. [REST-API anbinden, CRUD vorbereiten und Ladezustände anzeigen](vue-rest-crud.md)
5. [Wiederverwendbare Komponenten, Formularvalidierung, Suche, Filter und Pagination](vue-listen-und-formulare.md)
6. [Aufgabenliste mit SCSS gestalten](vue-aufgabenliste-scss.md)
7. [Unit-Tests für die Aufgabenliste mit Vitest schreiben](vue-tests.md)
8. [Einen Browsertest für die Aufgabenliste mit Playwright schreiben](vue-aufgabenliste-e2e.md)
9. [Produktionsbuild der Aufgabenliste mit API prüfen](vue-aufgabenliste-build.md)

Die Reihenfolge gilt für den vollständigen Lernpfad. Wenn du direkt die REST-Anbindung üben möchtest, kannst du nach Kapitel 1 zu Kapitel 4 springen.

Optional nach Kapitel 3: [Gemeinsame Hinweise in der Aufgabenliste mit Pinia steuern](vue-aufgabenliste-pinia.md).
