In Diesem Reop sind schrit für schritt Anleitungen enthalten, um eine Technologie oder ein tool zu installieren und in betrieb zu nehmen.

## Nötiges Schema der Anleitungen

Alle Anleitungen müssen diesem Schema folgen.

### Definition des Inhalts

````markdown

# Installation und Setup von Vue.js

Um Vue.js zu installieren und betriebsbereit einzurichten, müssen folgende Schritte ausgeführt werden.

```

Die Schritte Selber müssen so definiert werden

```markdown

## [nötig] <Erklährung des Schritts als überschrift> #tag-für-überschrift-wenn-darauf-verwiesen-werden-muss

```powershell
<command für powershell zum einrichten>
```

<kurze erkährung des commands. Dieser erklährung sollte sich kurz halten>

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
- Vue.js installation und einrichtung
- CICD Installation und einrichtung
