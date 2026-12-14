# Vue 3 mit Composition API und TypeScript einrichten

Dieses Kapitel legt das Grundprojekt für eine Aufgabenliste an. Eine Vue-Komponente zeigt Aufgaben mit einem typisierten Datenmodell an und berechnet die Zahl der offenen Aufgaben.

## dependencies.

### Node.js und npm

```powershell
node --version
npm.cmd --version
```

Node.js sollte `v22.18.0` oder neuer aus der Reihe `v22` beziehungsweise mindestens `v24.12.0` sein. npm gibt eine eigene Versionsnummer aus. Falls ein Befehl fehlt oder die Node.js-Version zu alt ist, folge der [Node.js- und npm-Anleitung](node-js-windows.md).

## [skippable] TypeScript-Grundprojekt erzeugen

Öffne PowerShell in einem leeren Zielordner. Falls du schon ein TypeScript-Projekt mit `create-vue` angelegt hast, öffne stattdessen dessen Ordner und steige beim nächsten Schritt ein. In diesem Workspace ist `neu` ein Beispiel für ein solches Grundprojekt.

```powershell
npm.cmd create vue@latest . '--' --typescript
```

Der Punkt bezeichnet den aktuellen Ordner. Bestätige bei Bedarf die Installation von `create-vue` mit `y`. Wenn ein Paketname abgefragt wird, gib `vue-aufgaben` ein. Brich eine Nachfrage zum Löschen vorhandener Dateien mit `Strg+C` ab. [Offizieller Vue-Schnellstart](https://vuejs.org/guide/quick-start.html#creating-a-vue-application)

## [nötig] Abhängigkeiten installieren und Quellordner vorbereiten

```powershell
npm.cmd install
npm.cmd pkg get scripts.type-check
New-Item -ItemType Directory -Force -Path 'src/types', 'src/views' | Out-Null
```

Die Ausgabe für `scripts.type-check` sollte `vue-tsc --build` enthalten. Die Ordner sind für das Datenmodell und die Seiten der App vorgesehen.

## [nötig] Datenmodell definieren

Datei: `/src/types/task.ts`

```ts
export interface TaskInput {
  title: string
  done: boolean
}

export interface Task extends TaskInput {
  id: string
}
```

`TaskInput` beschreibt die Felder, die das Formular an die API sendet. Eine gespeicherte `Task` hat zusätzlich eine ID.

## [nötig] Eine Seite mit der Composition API schreiben

Datei: `/src/views/TasksView.vue`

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

```ts
import { createApp } from 'vue'
import App from './App.vue'

createApp(App).mount('#app')
```

`mount('#app')` verbindet Vue mit dem Platzhalter aus `index.html`.

## [nötig] Typen und Startseite prüfen

```powershell
npm.cmd run type-check
npm.cmd run dev
```

Öffne die Adresse aus der Zeile `Local`. Du solltest zwei Aufgaben und die Angabe `1 offen` sehen. Beende den Server mit `Strg+C`. Richte dann [Git für den Projektverlauf](git-projektverlauf.md) ein.
