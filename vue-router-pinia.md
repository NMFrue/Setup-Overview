# Vue Router einrichten und bei Bedarf Pinia verwenden

Vue Router ordnet URLs den Seiten `Aufgaben` und `Info` zu. Die optionale Pinia-Übung speichert eine Einstellung, die auf einer Seite geändert und in der App-Hülle verwendet wird.

## dependencies.

### Vue 3 mit TypeScript

```powershell
Test-Path -LiteralPath 'src/views/TasksView.vue' -PathType Leaf
npm.cmd run type-check
```

`True` und ein Typcheck ohne Fehler zeigen, dass das Grundprojekt bereit ist. Falls die Datei oder das npm-Skript fehlt, folge der [Anleitung für Vue mit TypeScript](vue-composition-typescript.md).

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

## [skippable] Pinia für gemeinsam verwendete Einstellungen installieren #pinia

Führe die folgenden Pinia-Schritte aus, wenn eine Einstellung an mehreren Stellen der App gebraucht wird. Die Aufgabenliste selbst kann ihren Zustand auf der Aufgabenseite verwalten.

```powershell
npm.cmd install pinia @vue/devtools-api
```

Fahre mit den folgenden Pinia-Schritten nach erfolgreicher Installation fort. [Pinia installieren und einrichten](https://pinia.vuejs.org/getting-started.html)

## [depends on #pinia] Store-Ordner vorbereiten

```powershell
New-Item -ItemType Directory -Force -Path 'src/stores' | Out-Null
```

In diesem Ordner legst du den Store an.

## [depends on #pinia] Store anlegen

Datei: `/src/stores/preferences.ts`

Lege die Datei neu an.

```ts
import { defineStore } from 'pinia'
import { ref } from 'vue'

export const usePreferencesStore = defineStore('preferences', () => {
  const showTips = ref(true)
  return { showTips }
})
```

Der Store hält die gemeinsame Einstellung `showTips`.

## [depends on #pinia] Pinia beim App-Start registrieren

Datei: `/src/main.ts`

Ersetze den bisherigen Dateiinhalt.

```ts
import { createPinia } from 'pinia'
import { createApp } from 'vue'
import App from './App.vue'
import { router } from './router'

createApp(App).use(createPinia()).use(router).mount('#app')
```

`use(createPinia())` registriert Pinia vor dem Einblenden der App.

## [depends on #pinia] Einstellung auf der Info-Seite bearbeiten

Datei: `/src/views/InfoView.vue`

Ersetze den bisherigen Dateiinhalt.

```vue
<script setup lang="ts">
import { usePreferencesStore } from '../stores/preferences'

const preferences = usePreferencesStore()
</script>

<template>
  <h1>Info</h1>
  <p>In dieser App verwaltest du eine Aufgabenliste.</p>
  <label>
    <input v-model="preferences.showTips" type="checkbox" />
    Hinweise anzeigen
  </label>
</template>
```

Das Kontrollkästchen schreibt über `v-model` in den Store.

## [depends on #pinia] Einstellung in der App-Hülle lesen

Datei: `/src/App.vue`

Ersetze den bisherigen Dateiinhalt.

```vue
<script setup lang="ts">
import { RouterLink, RouterView } from 'vue-router'
import { usePreferencesStore } from './stores/preferences'

const preferences = usePreferencesStore()
</script>

<template>
  <div class="layout">
    <nav aria-label="Hauptnavigation">
      <RouterLink :to="{ name: 'tasks' }">Aufgaben</RouterLink>
      <RouterLink :to="{ name: 'info' }">Info</RouterLink>
    </nav>
    <p v-if="preferences.showTips">Wähle „Aufgaben“, um die Liste zu öffnen.</p>
    <main>
      <RouterView />
    </main>
  </div>
</template>
```

Die App-Hülle zeigt den Hinweis an, solange `showTips` aktiv ist.

## [depends on #pinia] Typen des Stores prüfen

```powershell
npm.cmd run type-check
```

Starte den Entwicklungsserver nach einem Typcheck ohne Fehler.

## [depends on #pinia] Gemeinsamen Zustand im Browser prüfen

```powershell
npm.cmd run dev
```

Schalte auf `Info` die Hinweise aus. Der Hinweis über dem Seiteninhalt verschwindet und bleibt beim Wechsel zu `Aufgaben` ausgeblendet. Beim Neuladen startet die Einstellung mit dem Anfangswert. Speichere die optionale Erweiterung bei Bedarf in einem eigenen Git-Commit.

Weiter zur [REST-API und den CRUD-Operationen](vue-rest-crud.md).
