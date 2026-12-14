# Vue Router einrichten

Vue Router ordnet URLs den Seiten `Aufgaben` und `Info` zu. Über die Navigation wechselst du zwischen beiden Seiten.

## dependencies.

### Vue 3 mit TypeScript

```powershell
Test-Path -LiteralPath 'src/views/TasksView.vue' -PathType Leaf
```

`True` bestätigt, dass die Aufgabenseite im Projekt angelegt ist. Bei `False` folge der [Anleitung für Vue mit TypeScript](vue-composition-typescript.md).

### Erfolgreicher Typcheck des Grundprojekts

```powershell
npm.cmd run type-check
```

Fahre nach einem Typcheck ohne Fehler fort. Falls der Befehl scheitert, gehe zum [TypeScript-Prüfschritt im Grundprojekt](vue-composition-typescript.md#nötig-typescript-prüfen) zurück.

## [nötig] Vue Router installieren

Wenn der Entwicklungsserver noch läuft, beende ihn mit `Strg+C`.

```powershell
npm.cmd install vue-router
```

Fahre mit den Dateiänderungen fort, sobald npm Vue Router erfolgreich installiert hat. Bei einem Downloadfehler prüfe [npm-Registry und Cache-Zugriff](vue-composition-typescript.md#skippable-registry-verbindung-bei-einem-downloadfehler-prüfen).

## [nötig] Info-Seite anlegen

Datei: `/src/views/InfoView.vue`

Lege die Datei neu an.

```vue
<template>
  <h1>Info</h1>
  <p>In dieser App verwaltest du eine Aufgabenliste.</p>
</template>
```

Die Info-Seite bildet die zweite Route der Aufgaben-App.

## [nötig] Routen definieren

Datei: `/src/router.ts`

Lege die Datei neu an.

```ts
import { createRouter, createWebHistory } from 'vue-router'
import InfoView from './views/InfoView.vue'
import TasksView from './views/TasksView.vue'

export const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes: [
    { path: '/', name: 'tasks', component: TasksView },
    { path: '/info', name: 'info', component: InfoView },
  ],
})
```

`createWebHistory` ergibt URLs wie `/info`. Der [Produktionsbuild-Leitfaden](vite-produktionsbuild.md) erklärt, wie der Webserver direkte Aufrufe solcher URLs bedient. [Vue Router](https://router.vuejs.org/guide/essentials/history-mode.html)

## [nötig] Router beim App-Start registrieren

Datei: `/src/main.ts`

Ersetze den bisherigen Dateiinhalt.

```ts
import { createApp } from 'vue'
import App from './App.vue'
import { router } from './router'

createApp(App).use(router).mount('#app')
```

`use(router)` macht die Routen in der Vue-App verfügbar.

## [nötig] Navigation und Seitenbereich einbauen

Datei: `/src/App.vue`

Ersetze den bisherigen Dateiinhalt.

```vue
<script setup lang="ts">
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <div class="layout">
    <nav aria-label="Hauptnavigation">
      <RouterLink :to="{ name: 'tasks' }">Aufgaben</RouterLink>
      <RouterLink :to="{ name: 'info' }">Info</RouterLink>
    </nav>
    <main>
      <RouterView />
    </main>
  </div>
</template>
```

`RouterLink` wechselt die Route. `RouterView` zeigt die Komponente der aktuellen Route an.

## [nötig] Typen der Router-Konfiguration prüfen

```powershell
npm.cmd run type-check
```

Starte den Entwicklungsserver nach einem Typcheck ohne Fehler.

## [nötig] Navigation im Browser prüfen

```powershell
npm.cmd run dev
```

Rufe die Adresse aus `Local` auf, klicke auf `Info` und lade die Seite unter `/info` neu. Klicke anschließend auf `Aufgaben`. Beende den Entwicklungsserver mit `Strg+C`. [Halte diesen Stand in Git fest](git-projektverlauf.md#nötig-nach-jedem-abgeschlossenen-kapitel-einen-commit-festhalten).

Weiter zur [REST-API und den CRUD-Operationen](vue-rest-crud.md). Wenn du eine Einstellung an mehreren Stellen der App verwenden willst, kannst du nach diesem Kapitel [Pinia ergänzen](vue-pinia.md).
