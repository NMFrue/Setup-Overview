# Unit-Tests mit Vitest und E2E-Test mit Playwright einrichten

Vitest prüft die Validierung, das Debouncing und die Pagination. Playwright öffnet die App in Chromium und prüft das Anlegen, Bearbeiten, Wiederfinden und Löschen einer Aufgabe mit einem eigenen API-Prozess.

## dependencies.

Prüfe die Voraussetzungen von oben nach unten in PowerShell im Projektordner. Wenn eine Prüfung fehlschlägt, folge dem Link im betreffenden Abschnitt und wiederhole die Prüfung, bevor du weitermachst.

### Vue-3-Grundprojekt mit TypeScript

```powershell
Test-Path -LiteralPath 'src/main.ts' -PathType Leaf
```

`True` bestätigt, dass der TypeScript-Einstiegspunkt vorhanden ist. Bei `False` öffne PowerShell im richtigen Projektordner oder [lege das TypeScript-Grundprojekt an](vue-composition-typescript.md).

### REST-API für den Playwright-Test

```powershell
Test-Path -LiteralPath 'server/tasks.mjs' -PathType Leaf
```

`True` bestätigt, dass das lokale Backend vorhanden ist. Bei `False` [richte die REST-API und den Vite-Proxy ein](vue-rest-crud.md).

### Titelvalidierung für den Vitest-Test

```powershell
Test-Path -LiteralPath 'src/validation/task.ts' -PathType Leaf
```

`True` bestätigt, dass die Validierungsfunktion vorhanden ist. Bei `False` [definiere die Regeln für den Aufgabentitel](vue-listen-und-formulare.md#nötig-regeln-für-den-aufgabentitel-definieren).

### Aufgabenformular für den Playwright-Test

```powershell
Test-Path -LiteralPath 'src/components/TaskForm.vue' -PathType Leaf
```

`True` bestätigt, dass die Formularkomponente vorhanden ist. Bei `False` [erstelle das Aufgabenformular](vue-listen-und-formulare.md#nötig-ein-formular-für-anlegen-und-bearbeiten-schreiben) und verbinde es mit der Aufgabenseite wie im selben Kapitel beschrieben.

### Suche, Filter und Pagination für den Vitest-Test

```powershell
Test-Path -LiteralPath 'src/composables/useTaskQuery.ts' -PathType Leaf
```

`True` bestätigt, dass die Listenlogik vorhanden ist. Bei `False` [implementiere Debouncing, Filter und Pagination](vue-listen-und-formulare.md#nötig-debouncing-statusfilter-und-pagination-umsetzen).

### Erfolgreicher Typcheck vor der Testinstallation

```powershell
npm.cmd run type-check
```

Fahre mit der Testinstallation fort, sobald der Typcheck ohne Fehler endet. Falls das Skript fehlt, folge dem [TypeScript-Prüfschritt im Grundprojekt](vue-composition-typescript.md#nötig-typescript-prüfen). Bei einem Typfehler öffne die im Fehler genannte Datei und prüfe sie gegen das entsprechende Kapitel.

## [nötig] Vitest installieren

```powershell
npm.cmd install --save-dev vitest
```

Fahre mit dem Testskript fort, sobald npm Vitest erfolgreich installiert hat. [Vitest installieren](https://vitest.dev/guide/)

## [nötig] Unit-Test-Skript anlegen

```powershell
npm.cmd pkg set 'scripts.test:unit=vitest run'
```

`vitest run` führt die Tests einmal aus und beendet sich danach.

## [nötig] Vitest auf Unit-Tests beschränken

Datei: `/vitest.config.ts`

Lege die Datei neu an.

```ts
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: { include: ['src/**/*.test.ts'] },
})
```

Diese Konfiguration sammelt Logiktests im Quellordner. Die Browser-Tests übernimmt Playwright im Ordner `e2e`.

## [nötig] Titelvalidierung testen

Datei: `/src/validation/task.test.ts`

Lege die Datei neu an.

```ts
import { describe, expect, it } from 'vitest'
import { validateTaskTitle } from './task'

describe('validateTaskTitle', () => {
  it('weist leere und zu kurze Titel zurück', () => {
    expect(validateTaskTitle('   ')).toBe('Gib mindestens 3 Zeichen ein.')
    expect(validateTaskTitle('ab')).toBe('Gib mindestens 3 Zeichen ein.')
  })

  it('akzeptiert gültige Titel und prüft die Obergrenze', () => {
    expect(validateTaskTitle('  Vue  ')).toBe('')
    expect(validateTaskTitle('x'.repeat(80))).toBe('')
    expect(validateTaskTitle('x'.repeat(81))).toBe('Gib höchstens 80 Zeichen ein.')
  })
})
```

Die Tests decken leere Eingaben und beide Längengrenzen ab.

## [nötig] Debouncing und Pagination testen

Datei: `/src/composables/useTaskQuery.test.ts`

Lege die Datei neu an.

```ts
import { effectScope, nextTick, ref } from 'vue'
import { describe, expect, it, vi } from 'vitest'
import type { Task } from '../types/task'
import { useTaskQuery } from './useTaskQuery'

describe('useTaskQuery', () => {
  it('wendet erst nach dem letzten Timer die jüngste Suche an', async () => {
    vi.useFakeTimers()
    const scope = effectScope()
    try {
      const tasks = ref<Task[]>([
        { id: '1', title: 'Vue ausprobieren', done: true },
        { id: '2', title: 'API anbinden', done: false },
      ])
      const query = scope.run(() => useTaskQuery(tasks))!

      query.search.value = 'api'
      await nextTick()
      vi.advanceTimersByTime(200)
      query.search.value = 'vue'
      await nextTick()
      vi.advanceTimersByTime(299)
      expect(query.visibleTasks.value).toHaveLength(2)

      vi.advanceTimersByTime(1)
      expect(query.visibleTasks.value.map((task) => task.id)).toEqual(['1'])
    } finally {
      scope.stop()
      vi.useRealTimers()
    }
  })

  it('wechselt nach einem Löschvorgang auf eine gültige Seite', async () => {
    const scope = effectScope()
    try {
      const tasks = ref<Task[]>(Array.from({ length: 6 }, (_, index) => ({
        id: String(index + 1), title: `Aufgabe ${index + 1}`, done: false,
      })))
      const query = scope.run(() => useTaskQuery(tasks))!

      query.page.value = 2
      expect(query.visibleTasks.value.map((task) => task.id)).toEqual(['6'])

      tasks.value = tasks.value.slice(0, 5)
      await nextTick()
      expect(query.page.value).toBe(1)
      expect(query.visibleTasks.value).toHaveLength(5)
    } finally {
      scope.stop()
    }
  })
})
```

Die künstliche Uhr macht beide Eingaben reproduzierbar. `scope.stop()` räumt die Vue-Watcher nach jedem Test auf.

## [nötig] Unit-Tests ausführen

```powershell
npm.cmd run test:unit
```

Vitest sollte zwei Testdateien mit insgesamt vier bestandenen Tests melden.

## [nötig] Playwright installieren

```powershell
npm.cmd install --save-dev @playwright/test
```

Fahre nach erfolgreicher Installation mit dem Browser-Download fort. Bei einem Fehler beim Paketdownload prüfe [npm-Registry und Cache-Zugriff](vue-composition-typescript.md#skippable-registry-verbindung-bei-einem-downloadfehler-prüfen).

## [nötig] Chromium für Playwright herunterladen

```powershell
npx.cmd playwright install chromium
```

Warte, bis Playwright den Browser bereitgestellt hat. Scheitert der Download, behebe die gemeldete Ursache und wiederhole diesen Befehl, bevor du den E2E-Test startest. [Playwright installieren](https://playwright.dev/docs/intro)

## [nötig] E2E-Skript und Testordner anlegen

```powershell
npm.cmd pkg set 'scripts.test:e2e=playwright test'
New-Item -ItemType Directory -Force -Path 'e2e' | Out-Null
```

Das npm-Skript startet Playwright. Im Ordner `e2e` legst du den Browsertest an.

## [nötig] Start der Testserver konfigurieren

Datei: `/playwright.config.ts`

Lege die Datei neu an.

```ts
import { defineConfig } from '@playwright/test'

const api = 'http://127.0.0.1:3002'
const app = 'http://127.0.0.1:4174'

export default defineConfig({
  testDir: './e2e',
  use: { baseURL: app, browserName: 'chromium' },
  webServer: [
    {
      command: 'node server/tasks.mjs 3002',
      url: `${api}/api/tasks`,
      reuseExistingServer: false,
    },
    {
      command: 'npm run dev -- --host 127.0.0.1 --port 4174 --strictPort',
      url: app,
      env: { TASKS_API_TARGET: api },
      reuseExistingServer: false,
    },
  ],
})
```

Playwright startet App und API, wartet auf beide URLs und beendet die Prozesse nach dem Test. Die API auf Port `3002` startet mit frischen Beispieldaten. Der Test greift über den Vite-Proxy auf diese API zu. [Testserver in Playwright](https://playwright.dev/docs/test-webserver)

## [nötig] Einen CRUD-Ablauf im Browser testen

Datei: `/e2e/tasks.spec.ts`

Lege die Datei neu an.

```ts
import { expect, test } from '@playwright/test'

test('Aufgabe validieren, anlegen, bearbeiten, nachladen und löschen', async ({ page }) => {
  const title = 'E2E-Testaufgabe'
  const edited = 'E2E-Testaufgabe bearbeitet'
  await page.goto('/')

  await page.getByRole('button', { name: 'Aufgabe anlegen' }).click()
  await expect(page.getByRole('alert')).toHaveText('Gib mindestens 3 Zeichen ein.')

  await page.getByLabel('Titel').fill(title)
  await page.getByRole('button', { name: 'Aufgabe anlegen' }).click()
  const createdRow = page.getByRole('listitem').filter({ hasText: title })
  await expect(createdRow).toBeVisible()

  await createdRow.getByRole('button', { name: 'Bearbeiten' }).click()
  await page.getByLabel('Titel').fill(edited)
  await page.getByRole('button', { name: 'Änderungen speichern' }).click()
  const editedRow = page.getByRole('listitem').filter({ hasText: edited })
  await expect(editedRow).toBeVisible()

  await page.reload()
  await page.getByRole('searchbox', { name: 'Suche' }).fill(edited)
  await expect(editedRow).toBeVisible()

  await editedRow.getByRole('button', { name: 'Löschen' }).click()
  await expect(page.getByText('Keine Aufgaben passen zur Auswahl.')).toBeVisible()
})
```

Der Test benutzt dieselben Bedienelemente wie ein Nutzer. Das Neuladen und die Suche prüfen, dass der Server die Änderung gespeichert hat.

## [nötig] E2E-Test ausführen

```powershell
npm.cmd run test:e2e
```

Playwright sollte `1 passed` melden. Falls ein Testserver wegen eines belegten Ports scheitert, prüfe, ob noch eine eigene Testinstanz auf Port `3002` oder `4174` läuft. Beende diese Instanz und wiederhole den Test. Die Testdateien, Konfiguration und das aktualisierte `package-lock.json` gehören in den Test-Commit. Weiter mit dem [Vite-Produktionsbuild](vite-produktionsbuild.md).
