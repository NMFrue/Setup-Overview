# Eine Aufgabenseite mit Vue und TypeScript bauen

In dieser Übung ersetzt du die Vue-Startseite durch eine einfache Aufgabenliste. Die Beispielaufgaben liegen zunächst direkt in der Komponente.

## dependencies.

### Vue-Grundprojekt mit TypeScript

```powershell
Test-Path -LiteralPath 'src/main.ts' -PathType Leaf
```

`True` bestätigt, dass dein TypeScript-Projekt einen Einstiegspunkt hat. Bei `False` folge der [Vue-Installation](vue-js-3-windows.md) mit der Variante `--typescript`.

## [nötig] Ordner für Datenmodell und Seite anlegen

```powershell
New-Item -ItemType Directory -Force -Path 'src/types', 'src/views' | Out-Null
```

Die Dateipfade in den folgenden Schritten beginnen im Projektordner. Wenn du im Windows-Editor eine neue Datei speicherst, wähle den Dateityp **Alle Dateien** und gib den gezeigten Dateinamen mit Endung ein.

## [nötig] Datenmodell definieren

Datei: `/src/types/task.ts`

Lege die Datei neu an.

```ts
export interface TaskInput {
  title: string
  done: boolean
}

export interface Task extends TaskInput {
  id: string
}
```

`TaskInput` beschreibt Titel und Status einer neuen Aufgabe. Eine `Task` hat zusätzlich eine ID, anhand derer Vue sie in der Liste eindeutig zuordnen kann.

## [nötig] Eine Seite mit der Composition API schreiben

Datei: `/src/views/TasksView.vue`

Lege die Datei neu an.

```vue
<script setup lang="ts">
import { computed, ref } from 'vue'
import type { Task } from '../types/task'

const tasks = ref<Task[]>([
  { id: '1', title: 'Vue ausprobieren', done: true },
  { id: '2', title: 'Aufgabenliste aufbauen', done: false },
])

const openCount = computed(() => tasks.value.filter((task) => !task.done).length)
</script>

<template>
  <h1>Aufgaben</h1>
  <p>{{ openCount }} offen</p>
  <ul>
    <li v-for="task in tasks" :key="task.id">{{ task.title }}</li>
  </ul>
</template>
```

`<script setup lang="ts">` aktiviert TypeScript in der Komponente. `ref` hält veränderliche Daten, `computed` berechnet einen Wert aus diesen Daten. Im Template kannst du beide direkt verwenden. [Composition API mit TypeScript](https://vuejs.org/guide/typescript/composition-api.html)

## [nötig] App mit der Aufgabenseite verbinden

Datei: `/src/App.vue`

Ersetze den bisherigen Dateiinhalt.

```vue
<script setup lang="ts">
import TasksView from './views/TasksView.vue'
</script>

<template>
  <main class="layout">
    <TasksView />
  </main>
</template>
```

`App.vue` zeigt die Aufgabenseite als eigene Komponente an.

## [nötig] Einstiegspunkt setzen

Datei: `/src/main.ts`

Ersetze den bisherigen Dateiinhalt.

```ts
import { createApp } from 'vue'
import App from './App.vue'

createApp(App).mount('#app')
```

`mount('#app')` verbindet Vue mit dem Platzhalter aus `index.html`.

## [nötig] Entwicklungsserver starten und Startseite prüfen

Führe nach den Dateiänderungen den [Typcheck](vue-composition-typescript.md#nötig-typescript-prüfen-typcheck) aus. Starte die Übung nach einem Typcheck ohne Fehler.

```powershell
npm.cmd run dev
```

Öffne die Adresse aus der Zeile `Local` im Browser. Du solltest die Überschrift „Aufgaben“, die Angabe `1 offen` und die Einträge „Vue ausprobieren“ und „Aufgabenliste aufbauen“ sehen. Beende den Server mit `Strg+C`. Richte dann [Git für den Projektverlauf](git-projektverlauf.md) ein.
