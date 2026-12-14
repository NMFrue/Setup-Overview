# Gemeinsamen Vue-Zustand mit Pinia verwalten

In diesem optionalen Kapitel speichert Pinia die Einstellung „Hinweise anzeigen“. Du änderst sie auf der Info-Seite und liest sie in der App-Hülle. Für das Beispiel verwendest du die Navigation aus dem Router-Kapitel.

## dependencies.

### Router-Konfiguration des Übungsprojekts

```powershell
Test-Path -LiteralPath 'src/router.ts' -PathType Leaf
```

`True` bestätigt, dass die Router-Datei im Projekt liegt. Bei `False` [richte die Navigation mit Vue Router ein](vue-router.md).

### Info-Seite für die Beispiel-Einstellung

```powershell
Test-Path -LiteralPath 'src/views/InfoView.vue' -PathType Leaf
```

`True` bestätigt, dass die Info-Seite vorhanden ist. Bei `False` [lege die Info-Seite an](vue-router.md#nötig-info-seite-anlegen).

## [nötig] Pinia installieren

Falls der Entwicklungsserver noch läuft, beende ihn mit `Strg+C`.

```powershell
npm.cmd install pinia @vue/devtools-api
```

Fahre mit den folgenden Pinia-Schritten nach erfolgreicher Installation fort. [Pinia installieren und einrichten](https://pinia.vuejs.org/getting-started.html)

## [nötig] Store-Ordner vorbereiten

```powershell
New-Item -ItemType Directory -Force -Path 'src/stores' | Out-Null
```

In diesem Ordner legst du den Store an.

## [nötig] Store anlegen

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

## [nötig] Pinia beim App-Start registrieren

Datei: `/src/main.ts`

Ergänze den Import für `createPinia` und füge `.use(createPinia())` vor `.use(router)` ein. Der Ausschnitt zeigt den Einstiegspunkt aus dem Router-Kapitel.

```ts
import { createPinia } from 'pinia'
import { createApp } from 'vue'
import App from './App.vue'
import { router } from './router'

createApp(App).use(createPinia()).use(router).mount('#app')
```

`use(createPinia())` registriert Pinia vor dem Einblenden der App.

## [nötig] Einstellung auf der Info-Seite bearbeiten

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

## [nötig] Einstellung in der App-Hülle lesen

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

## [nötig] Typen des Stores prüfen

```powershell
npm.cmd run type-check
```

Starte den Entwicklungsserver nach einem Typcheck ohne Fehler.

## [nötig] Gemeinsamen Zustand im Browser prüfen

```powershell
npm.cmd run dev
```

Schalte auf `Info` die Hinweise aus. Der Hinweis über dem Seiteninhalt verschwindet und bleibt beim Wechsel zu `Aufgaben` ausgeblendet. Beim Neuladen startet die Einstellung mit dem Anfangswert. Speichere die optionale Erweiterung bei Bedarf in einem eigenen Git-Commit.

Weiter zur [REST-API und den CRUD-Operationen](vue-rest-crud.md).
