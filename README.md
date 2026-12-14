In Diesem Reop sind schrit für schritt Anleitungen enthalten, um eine Technologie oder ein tool zu installieren und in betrieb zu nehmen.

## Nötiges Schema der Anleitungen

Alle Anleitungen müssen diesem Schema folgen.

### Definition des Inhalts

````markdown

# Installation und Setup von Vue.js

Um Vue.js zu installieren und betriebsbereit einzurichten, müssen folgende Schritte ausgeführt werden.


## dependencies.

Um dieses Projekt zu installieren ist eine andere installation vorraussetzung

### node.js

Checke ob Node.js installiert und bereit ist
```markdown
<befehl um zu checken ob node.js installiert ist
```

Interpretation: Wenn xy zu sehen ist, ist es korrekt installiert.

Wenn es nicht installiert ist folge zunächst die anleitung (Anleitung für Node.js)[pfad zur anleitung]


````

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



## Anleitungen

- Git installation und einrichtung
- [Vue.js 3 unter Windows installieren und starten](vue-js-3-windows.md)
- CICD Installation und einrichtung
