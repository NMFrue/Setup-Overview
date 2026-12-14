# Aufgabenliste mit SCSS gestalten

Ergänze Abstände, Navigation und Listenlayout im Übungsprojekt.

## dependencies.

### Installiertes Sass

```powershell
npm.cmd ls sass --depth=0
```

Ein Eintrag `sass@…` bestätigt die Installation. Falls er fehlt, [installiere Sass für Vite](vue-scss.md).

## [nötig] Ordner für Stile vorbereiten

```powershell
New-Item -ItemType Directory -Force -Path 'src/assets' | Out-Null
```

In diesem Ordner speicherst du die SCSS-Datei.

## [nötig] Projektstile anlegen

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

## [nötig] Stile am Einstiegspunkt importieren

Datei: `/src/main.ts`

Füge diese Importzeile ganz oben in der Datei ein.

```ts
import './assets/tasks.scss'
```

Durch den Import lädt Vite die Stile für die ganze App.

## [nötig] Darstellung prüfen

```powershell
npm.cmd run dev
```

Öffne die Adresse aus `Local`. Du solltest die Abstände und Hintergrundfarbe sehen. Sobald die Aufgabenseite auch [Formular und Listenzeilen](vue-listen-und-formulare.md) enthält, kannst du bei schmalem Browserfenster prüfen, wie Schaltflächen und Filter umbrechen. Starte die [REST-API](vue-rest-crud.md#nötig-api-starten), wenn du für diese Prüfung die Aufgaben aus der API laden willst. Beende Vite mit `Strg+C` und halte die Änderung in einem eigenen Git-Commit fest. Weiter zu den [Unit-Tests](vue-tests.md).
