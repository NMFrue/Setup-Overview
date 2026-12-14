# Vue-Projekt mit SCSS gestalten

Dieses optionale Kapitel ergänzt Abstände, Navigation und Listenlayout mit SCSS. Vite verarbeitet die Datei beim Start und beim Produktionsbuild.

## dependencies.

### Vue-App

```powershell
Test-Path -LiteralPath 'src/App.vue' -PathType Leaf
```

`True` bestätigt, dass du im Vue-Projekt bist. Bei `False` prüfe den Ordner oder [richte das TypeScript-Grundprojekt ein](vue-composition-typescript.md).

### Listenkomponente für die Aufgaben

```powershell
Test-Path -LiteralPath 'src/components/TaskRow.vue' -PathType Leaf
```

`True` bestätigt, dass die Listenzeile vorhanden ist. Bei `False` folge der [Anleitung für Formulare und Listen](vue-listen-und-formulare.md), bevor du das Listenlayout gestaltest.

## [skippable] Sass installieren #scss

Beende einen noch laufenden Vite-Server mit `Strg+C`.

```powershell
npm.cmd install --save-dev sass
```

Sass kompiliert die SCSS-Datei zu CSS. Fahre nach Erfolg mit dem Ordner für die Stile fort. [Vite und CSS-Präprozessoren](https://vite.dev/guide/features.html#css-pre-processors)

## [depends on #scss] Ordner für Stile vorbereiten

```powershell
New-Item -ItemType Directory -Force -Path 'src/assets' | Out-Null
```

In diesem Ordner speicherst du die SCSS-Datei.

## [depends on #scss] Projektstile anlegen

Datei: `/src/assets/tasks.scss`

Lege die Datei neu an.

```scss
$space: 0.75rem;
$accent: #145858;

body {
  margin: 0;
  font: 1rem/1.5 system-ui, sans-serif;
  color: #172323;
  background: #f5f8f8;
}

button, input, select {
  font: inherit;
}

.layout {
  max-width: 46rem;
  margin-inline: auto;
  padding: 1.5rem;

  nav, .task-controls, .task-row, fieldset {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: $space;
  }

  nav a {
    color: $accent;

    &[aria-current='page'] {
      font-weight: 700;
    }
  }

  .task-controls, .pagination {
    margin-block: 1rem;
  }

  .task-list {
    list-style: none;
    padding: 0;
  }

  .task-row {
    margin-block: $space;
    padding: $space;
    border: 1px solid #c9dada;
    background: white;

    span:first-child {
      flex: 1 1 12rem;
    }
  }
}
```

Die Variablen bündeln Abstand und Akzentfarbe. Die verschachtelten Regeln betreffen Elemente innerhalb von `.layout`.

## [depends on #scss] Stile am Einstiegspunkt importieren

Datei: `/src/main.ts`

Füge diese Importzeile ganz oben in der Datei ein.

```ts
import './assets/tasks.scss'
```

Durch den Import lädt Vite die Stile für beide Routen. Er funktioniert auch, wenn du Pinia eingerichtet hast.

## [depends on #scss] Darstellung prüfen

```powershell
npm.cmd run dev
```

Starte bei Bedarf die [REST-API in einer zweiten PowerShell](vue-rest-crud.md#nötig-api-starten). Öffne die Adresse aus `Local` und mache das Browserfenster schmaler. Die Schaltflächen und Filter sollten bei wenig Platz umbrechen. Beende Vite mit `Strg+C` und halte die Änderung in einem eigenen Git-Commit fest. Weiter zu den [Tests](vue-tests.md).
