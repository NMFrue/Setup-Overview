# REST-API und CRUD für die Aufgabenliste einrichten

Die Aufgabenliste liest ihre Daten von einer lokalen REST-API. Dieselbe API unterstützt das Anlegen, Bearbeiten und Löschen. Der kleine Node.js-Server ist das Backend für die Übung. Er speichert Änderungen im Arbeitsspeicher und lädt seine Beispieldaten bei jedem Neustart erneut.

## dependencies.

### Datenmodell der Aufgabenliste

```powershell
Test-Path -LiteralPath 'src/types/task.ts' -PathType Leaf
```

`True` bestätigt, dass die Datei mit den Typen für API-Client und Composable vorhanden ist. Bei `False` [lege das Datenmodell an](vue-aufgabenliste-grundlage.md#nötig-datenmodell-definieren).

## [nötig] Ordner für API und Vue-Logik anlegen

Beende einen noch laufenden Entwicklungsserver mit `Strg+C`.

```powershell
New-Item -ItemType Directory -Force -Path 'server', 'src/api', 'src/composables' | Out-Null
npm.cmd pkg set 'scripts.api=node server/tasks.mjs'
```

Das npm-Skript `api` startet den Node.js-Server in den nächsten Schritten.

## [nötig] Lokales REST-Backend anlegen

Datei: `/server/tasks.mjs`

Lege die Datei neu an.

```js
import { randomUUID } from 'node:crypto'
import { createServer } from 'node:http'

const seed = [
  { id: '1', title: 'Vue ausprobieren', done: true },
  { id: '2', title: 'REST-API anbinden', done: false },
  { id: '3', title: 'Formular prüfen', done: false },
  { id: '4', title: 'Suche ausprobieren', done: true },
  { id: '5', title: 'Filter testen', done: false },
  { id: '6', title: 'Build erstellen', done: false },
]
const tasks = new Map(seed.map((task) => [task.id, task]))
const port = Number(process.argv[2] ?? 3001)

function sendJson(response, status, value) {
  response.writeHead(status, { 'Content-Type': 'application/json; charset=utf-8' })
  response.end(JSON.stringify(value))
}

async function readTask(request) {
  request.setEncoding('utf8')
  let body = ''
  for await (const chunk of request) body += chunk

  try {
    const data = JSON.parse(body)
    const title = typeof data?.title === 'string' ? data.title.trim() : ''
    if (title.length < 3 || title.length > 80 || typeof data?.done !== 'boolean') {
      return null
    }
    return { title, done: data.done }
  } catch {
    return null
  }
}

const server = createServer(async (request, response) => {
  const { pathname } = new URL(request.url ?? '/', 'http://127.0.0.1')
  const method = request.method
  const itemMatch = /^\/api\/tasks\/([\w-]+)$/.exec(pathname)
  const id = itemMatch?.[1]

  if (pathname === '/api/tasks' && method === 'GET') {
    return sendJson(response, 200, [...tasks.values()])
  }
  if (pathname === '/api/tasks' && method === 'POST') {
    const input = await readTask(request)
    if (!input) return sendJson(response, 400, { message: 'Ungültige Aufgabe' })

    const task = { id: randomUUID(), ...input }
    tasks.set(task.id, task)
    return sendJson(response, 201, task)
  }

  if (id && tasks.has(id)) {
    if (method === 'GET') return sendJson(response, 200, tasks.get(id))
    if (method === 'PUT') {
      const input = await readTask(request)
      if (!input) return sendJson(response, 400, { message: 'Ungültige Aufgabe' })

      if (!tasks.has(id)) return sendJson(response, 404, { message: 'Aufgabe nicht gefunden' })
      const task = { id, ...input }
      tasks.set(id, task)
      return sendJson(response, 200, task)
    }
    if (method === 'DELETE') {
      tasks.delete(id)
      response.writeHead(204)
      return response.end()
    }
  }

  return sendJson(response, 404, { message: 'Route oder Aufgabe nicht gefunden' })
})

server.listen(port, '127.0.0.1', () => {
  console.log(`Aufgaben-API auf http://127.0.0.1:${port}/api/tasks`)
})
```

| Vorgang | HTTP-Befehl | Pfad | Erfolg |
| --- | --- | --- | --- |
| Liste lesen | `GET` | `/api/tasks` | `200` mit Aufgabenliste |
| Einzelne Aufgabe lesen | `GET` | `/api/tasks/{id}` | `200` mit Aufgabe |
| Anlegen | `POST` | `/api/tasks` | `201` mit neuer Aufgabe |
| Bearbeiten | `PUT` | `/api/tasks/{id}` | `200` mit aktualisierter Aufgabe |
| Löschen | `DELETE` | `/api/tasks/{id}` | `204` ohne Antwortinhalt |

## [nötig] API starten

```powershell
npm.cmd run api
```

Warte auf `Aufgaben-API auf http://127.0.0.1:3001/api/tasks`. Lass dieses Fenster mit dem laufenden Server geöffnet. Öffne für die folgenden Befehle eine zweite PowerShell im Projektordner.

## [nötig] CRUD direkt gegen die API prüfen

Führe die Zeilen nacheinander aus. Halte an, wenn eine Anfrage fehlschlägt. Die späteren Befehle verwenden die ID der gerade angelegten Testaufgabe.

```powershell
$tasksUrl = 'http://127.0.0.1:3001/api/tasks'
Invoke-RestMethod -Uri $tasksUrl
$newTask = Invoke-RestMethod -Uri $tasksUrl -Method Post -ContentType 'application/json' -Body (@{ title = 'API-Testaufgabe'; done = $false } | ConvertTo-Json)
$itemUrl = "$tasksUrl/$($newTask.id)"
Invoke-RestMethod -Uri $itemUrl -Method Put -ContentType 'application/json' -Body (@{ title = 'API-Testaufgabe bearbeitet'; done = $true } | ConvertTo-Json)
Invoke-RestMethod -Uri $itemUrl
Invoke-RestMethod -Uri $itemUrl -Method Delete
```

Die Liste enthält anfangs sechs Aufgaben. `PUT` und der anschließende `GET` zeigen den bearbeiteten Titel und `done = True`. Der letzte Befehl entfernt die eigens dafür angelegte Testaufgabe. Eine leere Ausgabe ist bei `204` normal.

## [nötig] Vite-Proxy für API-Anfragen setzen

Datei: `/vite.config.ts`

Ersetze für das Übungsprojekt den bisherigen Dateiinhalt. Wenn du bereits eigene Vite-Einstellungen hast, ergänze stattdessen den Eintrag `server.proxy` aus dem Beispiel.

```ts
import vue from '@vitejs/plugin-vue'
import { defineConfig } from 'vite'

export default defineConfig({
  plugins: [vue()],
  server: {
    proxy: {
      '/api': process.env.TASKS_API_TARGET ?? 'http://127.0.0.1:3001',
    },
  },
})
```

Der Browser ruft `/api` auf der gleichen Adresse wie die Vue-App auf. Vite leitet die Anfrage an Node.js weiter. `TASKS_API_TARGET` erlaubt dem E2E-Test eine separate API-Instanz. [Vite-Proxy](https://vite.dev/config/server-options#server-proxy)

## [nötig] Typisierten API-Client schreiben

Datei: `/src/api/tasks.ts`

Lege die Datei neu an.

```ts
import type { Task, TaskInput } from '../types/task'

async function request(path = '', options?: RequestInit): Promise<Response> {
  const response = await fetch(`/api/tasks${path}`, options)
  if (!response.ok) throw new Error(`API-Fehler (${response.status})`)
  return response
}

export async function listTasks(signal?: AbortSignal): Promise<Task[]> {
  const response = await request('', { signal })
  return (await response.json()) as Task[]
}

async function sendTask(method: 'POST' | 'PUT', path: string, input: TaskInput): Promise<Task> {
  const response = await request(path, {
    method,
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(input),
  })
  return (await response.json()) as Task
}

export function createTask(input: TaskInput): Promise<Task> {
  return sendTask('POST', '', input)
}

export function updateTask(id: string, input: TaskInput): Promise<Task> {
  return sendTask('PUT', `/${encodeURIComponent(id)}`, input)
}

export async function deleteTask(id: string): Promise<void> {
  await request(`/${encodeURIComponent(id)}`, { method: 'DELETE' })
}
```

`fetch` liefert auch für HTTP-Fehler einen `Response`. Prüfe deshalb `response.ok`. Die Typen des JSON-Ergebnisses entsprechen dem Datenformat der eigenen Übungs-API. Für `DELETE` mit Status `204` genügt die Statusprüfung. [Fetch und HTTP-Status](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch#checking_response_status)

## [nötig] API-Daten und Zustand in einem Composable bündeln

Datei: `/src/composables/useTasks.ts`

Lege die Datei neu an.

```ts
import { onMounted, onUnmounted, ref } from 'vue'
import { createTask, deleteTask, listTasks, updateTask } from '../api/tasks'
import type { Task, TaskInput } from '../types/task'

export function useTasks() {
  const tasks = ref<Task[]>([])
  const loading = ref(true)
  const loadError = ref('')
  const actionError = ref('')
  const saving = ref(false)
  let pendingLoad: AbortController | undefined

  async function load() {
    pendingLoad?.abort()
    const controller = new AbortController()
    pendingLoad = controller
    loading.value = true
    loadError.value = ''

    try {
      const result = await listTasks(controller.signal)
      if (!controller.signal.aborted) tasks.value = result
    } catch {
      if (!controller.signal.aborted) loadError.value = 'Die Aufgaben konnten nicht geladen werden.'
    } finally {
      if (pendingLoad === controller) {
        pendingLoad = undefined
        loading.value = false
      }
    }
  }

  async function mutate(action: () => Promise<void>): Promise<boolean> {
    if (saving.value) return false
    saving.value = true
    actionError.value = ''

    try {
      await action()
      return true
    } catch {
      actionError.value = 'Die Änderung ist fehlgeschlagen. Versuche es erneut.'
      return false
    } finally {
      saving.value = false
    }
  }

  function save(input: TaskInput, id?: string): Promise<boolean> {
    return mutate(async () => {
      if (id) {
        const updated = await updateTask(id, input)
        tasks.value = tasks.value.map((task) => (task.id === id ? updated : task))
      } else {
        const created = await createTask(input)
        tasks.value = [created, ...tasks.value]
      }
    })
  }

  function remove(id: string): Promise<boolean> {
    return mutate(async () => {
      await deleteTask(id)
      tasks.value = tasks.value.filter((task) => task.id !== id)
    })
  }

  onMounted(load)
  onUnmounted(() => pendingLoad?.abort())

  return { tasks, loading, loadError, actionError, saving, load, save, remove }
}
```

Der erste Abruf läuft beim Einblenden der Seite. Beim Verlassen der Seite wird ein noch laufender Abruf abgebrochen. Die Liste übernimmt Änderungen nach einer erfolgreichen Antwort des Servers.

## [nötig] Aufgabenseite mit Lade-, Fehler- und Leerzustand ausstatten

Datei: `/src/views/TasksView.vue`

Lege die Datei an oder ersetze ihren bisherigen Inhalt.

```vue
<script setup lang="ts">
import { useTasks } from '../composables/useTasks'

const { tasks, loading, loadError, load } = useTasks()
</script>

<template>
  <h1>Aufgaben</h1>
  <p v-if="loading" role="status">Aufgaben werden geladen …</p>
  <div v-else-if="loadError">
    <p role="alert">{{ loadError }}</p>
    <button type="button" @click="load">Erneut versuchen</button>
  </div>
  <p v-else-if="tasks.length === 0">Noch keine Aufgaben vorhanden.</p>
  <ul v-else>
    <li v-for="task in tasks" :key="task.id">{{ task.title }}</li>
  </ul>
</template>
```

Eine leere Liste ist eine erfolgreiche Antwort mit null Aufgaben. Bei einem Fehler kann der Nutzer den Abruf wiederholen.

## [nötig] Typen der API-Anbindung prüfen

```powershell
npm.cmd run type-check
```

Starte den Entwicklungsserver nach einem Typcheck ohne Fehler. Die API läuft weiter in der ersten PowerShell.

## [nötig] Laden und Fehlerbehandlung im Browser prüfen

Für die Browserprüfung kann `TasksView.vue` direkt aus `App.vue` oder über eine Route angezeigt werden. Wenn die Aufgabenseite noch nicht eingebunden ist, folge dem Schritt [App mit der Aufgabenseite verbinden](vue-aufgabenliste-grundlage.md#nötig-app-mit-der-aufgabenseite-verbinden).

```powershell
npm.cmd run dev
```

Öffne die Adresse aus `Local`. Du solltest die sechs Aufgaben vom Server sehen. Beende die API im ersten Fenster mit `Strg+C` und lade die Seite neu. Du solltest „Die Aufgaben konnten nicht geladen werden.“ sehen. Starte die API im ersten Fenster mit `npm.cmd run api` erneut. Klicke im Browser auf `Erneut versuchen`. Jetzt sollte die Liste wieder erscheinen. Bewahre diesen Stand bei Bedarf in einem Git-Commit auf und fahre mit [Formular, Suche und Liste](vue-listen-und-formulare.md) fort.
