# Wiederverwendbare Komponenten, Formular, Suche und Pagination

Ergänze die Aufgabenseite um ein Formular zum Anlegen und Bearbeiten, eine wiederverwendbare Listenzeile, eine Suche mit Debouncing, einen Statusfilter und Seitennavigation.

## dependencies.

### Lokale REST-API für Aufgaben

```powershell
Test-Path -LiteralPath 'server/tasks.mjs' -PathType Leaf
```

`True` bestätigt, dass die Serverdatei vorhanden ist. Bei `False` folge der [Anleitung zur REST-API](vue-rest-crud.md).

### Verbindung der Vue-Aufgabenseite zur REST-API

```powershell
Test-Path -LiteralPath 'src/composables/useTasks.ts' -PathType Leaf
```

`True` bestätigt, dass das Composable für Laden und Speichern vorhanden ist. Bei `False` setze beim [Anbinden der API an Vue](vue-rest-crud.md#nötig-typisierten-api-client-schreiben) an und arbeite das Kapitel zu Ende.

## [nötig] Ordner für Komponenten und Validierung anlegen

```powershell
New-Item -ItemType Directory -Force -Path 'src/components', 'src/validation' | Out-Null
```

Benutze dafür ein eigenes PowerShell-Fenster, wenn API und Entwicklungsserver bereits laufen. In den Ordnern legst du die wiederverwendbaren Komponenten und die Validierung an.

## [nötig] Regeln für den Aufgabentitel definieren

Datei: `/src/validation/task.ts`

Lege die Datei neu an.

```ts
export function validateTaskTitle(title: string): string {
  const length = title.trim().length
  if (length < 3) return 'Gib mindestens 3 Zeichen ein.'
  if (length > 80) return 'Gib höchstens 80 Zeichen ein.'
  return ''
}
```

Die Funktion prüft dieselben Grenzen wie das Backend. Die getrennte Funktion lässt sich später mit Vitest testen.

## [nötig] Ein Formular für Anlegen und Bearbeiten schreiben

Datei: `/src/components/TaskForm.vue`

Lege die Datei neu an.

```vue
<script setup lang="ts">
import { ref, useId } from 'vue'
import type { Task, TaskInput } from '../types/task'
import { validateTaskTitle } from '../validation/task'

const props = defineProps<{ task: Task | null; busy: boolean }>()
const emit = defineEmits<{ save: [input: TaskInput]; cancel: [] }>()

const titleId = useId()
const errorId = `${titleId}-error`
const title = ref(props.task?.title ?? '')
const done = ref(props.task?.done ?? false)
const error = ref('')

function submit() {
  error.value = validateTaskTitle(title.value)
  if (error.value) return

  emit('save', { title: title.value.trim(), done: done.value })
}
</script>

<template>
  <form class="task-form" novalidate @submit.prevent="submit">
    <fieldset :disabled="busy">
      <legend>{{ task ? 'Aufgabe bearbeiten' : 'Neue Aufgabe' }}</legend>
      <label :for="titleId">Titel</label>
      <input
        :id="titleId"
        v-model="title"
        required
        :aria-invalid="Boolean(error)"
        :aria-describedby="error ? errorId : undefined"
        @input="error = ''"
      />
      <p v-if="error" :id="errorId" role="alert">{{ error }}</p>
      <label><input v-model="done" type="checkbox" /> Erledigt</label>
      <button type="submit">{{ task ? 'Änderungen speichern' : 'Aufgabe anlegen' }}</button>
      <button v-if="task" type="button" @click="emit('cancel')">Abbrechen</button>
    </fieldset>
  </form>
</template>
```

Die Komponente erhält Daten über Props und meldet das Ergebnis über typisierte Events. `v-model` bindet die Eingabefelder. `novalidate` lässt die Komponente ihre eigene Fehlermeldung anzeigen. [Formulare in Vue](https://vuejs.org/guide/essentials/forms.html), [Props und Events mit TypeScript](https://vuejs.org/guide/typescript/composition-api.html)

## [nötig] Eine wiederverwendbare Listenzeile schreiben

Datei: `/src/components/TaskRow.vue`

Lege die Datei neu an.

```vue
<script setup lang="ts">
import type { Task } from '../types/task'

defineProps<{ task: Task; busy: boolean }>()
const emit = defineEmits<{ edit: []; remove: [] }>()
</script>

<template>
  <li class="task-row">
    <span>{{ task.title }}</span>
    <span>{{ task.done ? 'Erledigt' : 'Offen' }}</span>
    <button type="button" :disabled="busy" @click="emit('edit')">Bearbeiten</button>
    <button type="button" :disabled="busy" @click="emit('remove')">Löschen</button>
  </li>
</template>
```

Die Seite verwendet dieselbe Komponente für jede Aufgabe. Die Seite verbindet die Events mit ihrer Bearbeitungs- und Löschlogik.

## [nötig] Debouncing, Statusfilter und Pagination umsetzen

Datei: `/src/composables/useTaskQuery.ts`

Lege die Datei neu an.

```ts
import { computed, ref, watch } from 'vue'
import type { Ref } from 'vue'
import type { Task } from '../types/task'

const PAGE_SIZE = 5
const SEARCH_DELAY_MS = 300

export function useTaskQuery(tasks: Ref<Task[]>) {
  const search = ref('')
  const appliedSearch = ref('')
  const status = ref<'all' | 'open' | 'done'>('all')
  const page = ref(1)

  watch(search, (value, _previous, onCleanup) => {
    const timer = setTimeout(() => {
      appliedSearch.value = value.trim().toLocaleLowerCase('de-DE')
    }, SEARCH_DELAY_MS)
    onCleanup(() => clearTimeout(timer))
  })

  const filtered = computed(() => tasks.value.filter((task) => {
    const matchesStatus = status.value === 'all' || task.done === (status.value === 'done')
    return matchesStatus && task.title.toLocaleLowerCase('de-DE').includes(appliedSearch.value)
  }))

  const pageCount = computed(() => Math.max(1, Math.ceil(filtered.value.length / PAGE_SIZE)))
  const visibleTasks = computed(() => {
    const start = (page.value - 1) * PAGE_SIZE
    return filtered.value.slice(start, start + PAGE_SIZE)
  })

  watch([appliedSearch, status], () => { page.value = 1 })
  watch(pageCount, (count) => { page.value = Math.min(page.value, count) })

  return { search, status, page, pageCount, visibleTasks }
}
```

Debouncing wartet nach der letzten Eingabe 300 Millisekunden. Jede neue Eingabe räumt den bisherigen Timer auf. Suche und Filter laufen auf den bereits geladenen Aufgaben. Erst danach wird die gefilterte Liste in Seiten aufgeteilt. Eine neue Suche oder ein neuer Filter springt auf Seite 1. Nach dem Löschen bleibt die Seite innerhalb des gültigen Bereichs. [Vue-Watcher und Cleanup](https://vuejs.org/guide/essentials/watchers.html#side-effect-cleanup)

## [nötig] Formular, CRUD und Listenansicht verbinden

Datei: `/src/views/TasksView.vue`

Ersetze den bisherigen Dateiinhalt.

```vue
<script setup lang="ts">
import { computed, ref } from 'vue'
import TaskForm from '../components/TaskForm.vue'
import TaskRow from '../components/TaskRow.vue'
import { useTaskQuery } from '../composables/useTaskQuery'
import { useTasks } from '../composables/useTasks'
import type { TaskInput } from '../types/task'

const { tasks, loading, loadError, actionError, saving, load, save, remove } = useTasks()
const { search, status, page, pageCount, visibleTasks } = useTaskQuery(tasks)
const editingId = ref<string | null>(null)
const formVersion = ref(0)
const editingTask = computed(() => tasks.value.find((task) => task.id === editingId.value) ?? null)

async function saveTask(input: TaskInput) {
  if (await save(input, editingId.value ?? undefined)) {
    editingId.value = null
    formVersion.value += 1
  }
}

async function removeTask(id: string) {
  if (await remove(id) && editingId.value === id) editingId.value = null
}
</script>

<template>
  <h1>Aufgaben</h1>

  <p v-if="loading" role="status">Aufgaben werden geladen …</p>
  <div v-else-if="loadError">
    <p role="alert">{{ loadError }}</p>
    <button type="button" @click="load">Erneut versuchen</button>
  </div>

  <template v-else>
    <TaskForm
      :key="editingTask?.id ?? `new-${formVersion}`"
      :task="editingTask"
      :busy="saving"
      @save="saveTask"
      @cancel="editingId = null"
    />
    <p v-if="saving" role="status">Änderung wird übertragen …</p>
    <p v-if="actionError" role="alert">{{ actionError }}</p>

    <div class="task-controls">
      <label>Suche <input v-model="search" type="search" /></label>
      <label>
        Status
        <select v-model="status">
          <option value="all">Alle</option>
          <option value="open">Offen</option>
          <option value="done">Erledigt</option>
        </select>
      </label>
    </div>

    <p v-if="tasks.length === 0">Noch keine Aufgaben vorhanden.</p>
    <p v-else-if="visibleTasks.length === 0">Keine Aufgaben passen zur Auswahl.</p>
    <ul v-else class="task-list">
      <TaskRow
        v-for="task in visibleTasks"
        :key="task.id"
        :task="task"
        :busy="saving"
        @edit="editingId = task.id"
        @remove="removeTask(task.id)"
      />
    </ul>

    <nav v-if="pageCount > 1" class="pagination" aria-label="Seiten der Aufgabenliste">
      <button type="button" :disabled="page === 1" @click="page -= 1">Zurück</button>
      <span>Seite {{ page }} von {{ pageCount }}</span>
      <button type="button" :disabled="page === pageCount" @click="page += 1">Weiter</button>
    </nav>
  </template>
</template>
```

Der Schlüssel des Formulars wechselt beim Bearbeiten einer anderen Aufgabe oder nach erfolgreichem Speichern. So werden die Eingabefelder aus der ausgewählten Aufgabe oder leer neu aufgebaut. Während eine Änderung läuft, sind die Formularfelder und Bearbeitungsaktionen gesperrt.

## [nötig] Verhalten prüfen

```powershell
npm.cmd run type-check
```

Öffne die App nach einem Typcheck ohne Fehler. Falls die Prozesse noch fehlen, starte die [REST-API](vue-rest-crud.md#nötig-api-starten) und den [Vite-Entwicklungsserver](vue-rest-crud.md#nötig-laden-und-fehlerbehandlung-im-browser-prüfen) in jeweils einer eigenen PowerShell. Kontrolliere diese Abläufe.

- `Aufgabe anlegen` mit leeren Eingabefeldern zeigt die Validierung an. Ein gültiger Titel erzeugt einen Eintrag.
- `Bearbeiten` füllt das Formular mit der gewählten Aufgabe. Ändere Titel oder Status und speichere. Ein Neuladen liest die Änderung vom laufenden Server.
- `Löschen` entfernt die gewählte Aufgabe. Lege für diese Prüfung zuerst eine Testaufgabe an.
- Bei sechs Aufgaben und Status `Alle` stehen auf Seite 1 fünf Einträge und auf Seite 2 ein Eintrag. Tippe danach `vue` in die Suche und wähle `Erledigt`. Du solltest `Vue ausprobieren` sehen. Bei einer Suche ohne Treffer erscheint „Keine Aufgaben passen zur Auswahl.“

[Halte den Zwischenstand in Git fest](git-projektverlauf.md#nötig-nach-jedem-abgeschlossenen-kapitel-einen-commit-festhalten). Danach kannst du [SCSS ergänzen](vue-scss.md) oder mit den [Tests](vue-tests.md) fortfahren.
