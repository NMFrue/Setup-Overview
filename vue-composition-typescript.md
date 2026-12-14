# Vue 3 mit Composition API und TypeScript einrichten

Dieses Kapitel legt das Grundprojekt für eine Aufgabenliste an. Eine Vue-Komponente zeigt Aufgaben mit einem typisierten Datenmodell an und berechnet die Zahl der offenen Aufgaben.

## dependencies.

### Node.js

```powershell
node --version
```

Node.js sollte `v22.18.0` oder neuer aus der Reihe `v22` beziehungsweise mindestens `v24.12.0` sein. Falls der Befehl fehlt oder die Version zu alt ist, folge der [Node.js-Anleitung](node-js-windows.md).

### npm

```powershell
npm.cmd --version
```

Eine Versionsnummer bestätigt, dass npm verfügbar ist. Wenn der Befehl fehlt, folge der [Anleitung zur Installation von npm mit Node.js](node-js-windows.md).

Für die Projekterstellung und Paketinstallation braucht npm Zugriff auf `registry.npmjs.org` und Schreibzugriff auf seinen lokalen Cache.

## [nötig] Zielordner prüfen #zielordner

Öffne PowerShell in dem Ordner, in dem das Projekt liegt oder entstehen soll. Für ein neues Projekt wählst du einen leeren Ordner. Falls dort noch kein PowerShell-Fenster geöffnet ist, öffne den Ordner im Datei-Explorer, tippe `powershell` in die Adressleiste und drücke Enter.

```powershell
Get-Location
```

Die Ausgabe zeigt den Ordner, in dem du die folgenden Befehle ausführst.

## [skippable] TypeScript-Grundprojekt erzeugen #grundprojekt

Führe den Befehl aus, wenn du in einem leeren Ordner startest. Wenn dort schon ein mit `create-vue` erstelltes TypeScript-Projekt liegt, springe zu [Projektdateien prüfen](#nötig-projektdateien-prüfen-projektdateien).

```powershell
npm.cmd create vue@latest . '--' --typescript
```

Der Punkt bezeichnet den aktuellen Ordner. `--typescript` aktiviert TypeScript. Bestätige bei Bedarf die Installation von `create-vue` mit `y`. Wenn ein Paketname abgefragt wird, gib `vue-aufgaben` ein. Falls der Assistent weitere optionale Funktionen anbietet, lasse sie für dieses Grundprojekt weg. Brich eine Nachfrage zum Löschen vorhandener Dateien mit `Strg+C` ab.

Während des Downloads kann npm eine Weile ohne Ausgabe bleiben. Wenn nach etwa zwei Minuten weder eine Ausgabe noch eine Rückfrage erscheint, brich mit `Strg+C` ab und prüfe die Registry-Verbindung im nächsten Schritt. Springe nach erfolgreicher Projekterstellung zu [Projektdateien prüfen](#nötig-projektdateien-prüfen-projektdateien). [Offizieller Vue-Schnellstart](https://vuejs.org/guide/quick-start.html#creating-a-vue-application)

## [skippable] Registry-Verbindung bei einem Downloadfehler prüfen

Führe diesen Schritt aus, wenn der Download ohne Ausgabe hängt oder npm einen Fehler für `registry.npmjs.org` meldet, zum Beispiel `EACCES` für die Anfrage an `create-vue`.

```powershell
npm.cmd ping --fetch-retries=0 --fetch-timeout=10000
```

`PONG` zeigt, dass npm die Registry erreicht. Schlägt die Prüfung fehl, setze die Projekterstellung aus und wiederhole den Download, sobald die Registry erreichbar ist. Meldet npm zusätzlich ein Problem beim Schreiben der lokalen Logdatei, kannst du unabhängig davon den Cache im nächsten Schritt prüfen.

## [skippable] Lokalen npm-Cache bei einem Zugriffsfehler prüfen

Führe diesen Schritt aus, wenn npm meldet, dass es eine Logdatei im lokalen Cache nicht schreiben konnte.

```powershell
$npmCache = npm.cmd config get cache
$npmCache
Get-Acl -LiteralPath $npmCache -ErrorAction Stop
```

Der ausgegebene Pfad ist der npm-Cache. `Get-Acl` zeigt die Zugriffsregeln für diesen Ordner. Halte an, wenn PowerShell dabei einen Berechtigungsfehler meldet, etwa „Zugriff verweigert“ oder `UnauthorizedAccessException`. Falls die Regeln angezeigt werden, kannst du unter **Eigenschaften → Sicherheit** im Datei-Explorer die Schreibrechte deines Windows-Kontos überprüfen.

Wenn npm beide Probleme meldet, führe beide Prüfungen aus. Für den nächsten Versuch muss `npm.cmd ping` mit `PONG` antworten und dein Windows-Konto den Cache beschreiben können. Falls du die Zugriffsrechte auf einem verwalteten PC nicht selbst prüfen kannst, wende dich damit an den IT-Support.

## [nötig] Projektdateien prüfen #projektdateien

```powershell
Get-Location
Test-Path -LiteralPath 'package.json', 'src/main.ts', 'tsconfig.json' -PathType Leaf
```

Die Pfadangabe sollte den gewünschten Projektordner zeigen. Die drei Prüfzeilen gehören in dieser Reihenfolge zu `package.json`, `src/main.ts` und `tsconfig.json`. `True` bedeutet, dass die jeweilige Datei vorhanden ist. Sobald alle drei Zeilen `True` anzeigen, kannst du die Abhängigkeiten installieren.

- Zeigt PowerShell einen anderen Ordner, springe zurück zu [Zielordner prüfen](#nötig-zielordner-prüfen-zielordner).
- Zeigt PowerShell den richtigen, leeren Ordner, springe zurück zu [TypeScript-Grundprojekt erzeugen](#skippable-typescript-grundprojekt-erzeugen-grundprojekt). Wenn npm beim Erstellen einen Downloadfehler gemeldet hat, prüfe zuerst die [Registry-Verbindung](#skippable-registry-verbindung-bei-einem-downloadfehler-prüfen).
- Liegen bereits Dateien im Ordner und das TypeScript-Gerüst fehlt, springe zu [Zielordner prüfen](#nötig-zielordner-prüfen-zielordner). Öffne dort ein vollständiges TypeScript-Projekt oder wähle für eine Neuerstellung einen leeren Ordner. Wiederhole anschließend diese Prüfung.

## [nötig] Abhängigkeiten installieren

```powershell
npm.cmd install
```

Warte, bis die PowerShell-Eingabeaufforderung wieder erscheint. Falls die Paketinstallation fehlschlägt, halte bei diesem Schritt an.

## [nötig] TypeScript-Skript prüfen und Quellordner vorbereiten

```powershell
npm.cmd pkg get scripts.type-check
New-Item -ItemType Directory -Force -Path 'src/types', 'src/views' | Out-Null
```

Führe die Befehle einzeln aus. `npm.cmd pkg get` sollte `vue-tsc --build` ausgeben. Fahre mit dem Anlegen der Ordner fort, sobald das Skript vorhanden ist. Die Ordner sind für das Datenmodell und die Seiten der App vorgesehen.

Die Dateipfade in den folgenden Schritten beginnen im Projektordner. `/src/types/task.ts` ist also die Datei `task.ts` im Unterordner `src/types`. Kopiere jeweils den gesamten Codeblock in die angegebene Datei. Wenn du den Windows-Editor verwendest, wähle beim Speichern einer neuen Datei den Dateityp **Alle Dateien** und gib den gezeigten Dateinamen mit Endung ein.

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

## [nötig] TypeScript prüfen

```powershell
npm.cmd run type-check
```

Fahre mit dem Start des Entwicklungsservers fort, sobald der Typcheck ohne Fehler abgeschlossen ist.

## [nötig] Entwicklungsserver starten und Startseite prüfen

```powershell
npm.cmd run dev
```

Öffne die Adresse aus der Zeile `Local` im Browser. Du solltest die Überschrift „Aufgaben“, die Angabe `1 offen` und die Einträge „Vue ausprobieren“ und „Aufgabenliste aufbauen“ sehen. Beende den Server mit `Strg+C`. Richte dann [Git für den Projektverlauf](git-projektverlauf.md) ein.
