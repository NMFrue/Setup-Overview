# Unit-Tests für die Aufgabenliste mit Vitest schreiben

Die Tests prüfen die Titelvalidierung, die Suche mit Debouncing und die Pagination direkt.

## dependencies.

### Installiertes Vitest

```powershell
npm.cmd ls vitest --depth=0
```

Ein Eintrag `vitest@…` bestätigt die Installation. Falls er fehlt, [installiere Vitest und richte das Testskript ein](vitest.md).

### Vue für die Listenlogik

```powershell
npm.cmd ls vue --depth=0
```

Ein Eintrag `vue@3.…` bestätigt, dass Vue für die reaktive Listenlogik verfügbar ist. Falls er fehlt, springe zur [Paketinstallation des Vue-Projekts](vue-js-3-windows.md#nötig-pakete-installieren-pakete).

### Titelvalidierung

```powershell
Test-Path -LiteralPath 'src/validation/task.ts' -PathType Leaf
```

`True` bestätigt, dass die zu testende Validierungsfunktion vorhanden ist. Bei `False` [lege den Quellordner an](vue-listen-und-formulare.md#nötig-ordner-für-komponenten-listenlogik-und-validierung-anlegen-listenordner) und [definiere die Regeln für den Aufgabentitel](vue-listen-und-formulare.md#nötig-regeln-für-den-aufgabentitel-definieren).

### Listenlogik

```powershell
Test-Path -LiteralPath 'src/composables/useTaskQuery.ts' -PathType Leaf
```

`True` bestätigt, dass die zu testende Such- und Seitenlogik vorhanden ist. Bei `False` [lege den Quellordner an](vue-listen-und-formulare.md#nötig-ordner-für-komponenten-listenlogik-und-validierung-anlegen-listenordner) und [implementiere Debouncing, Filter und Pagination](vue-listen-und-formulare.md#nötig-debouncing-statusfilter-und-pagination-umsetzen).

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

Falls npm meldet, dass `test:unit` fehlt, [lege das Unit-Test-Skript an](vitest.md#nötig-unit-test-skript-anlegen). Den [Browsertest](vue-aufgabenliste-e2e.md) kannst du separat einrichten.
