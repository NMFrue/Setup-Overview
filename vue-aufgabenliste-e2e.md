# Einen Browsertest für die Aufgabenliste mit Playwright schreiben

Playwright öffnet die App in Chromium und prüft das Anlegen, Bearbeiten, Wiederfinden und Löschen einer Aufgabe. Der Test startet dafür eine eigene REST-API.

## dependencies.

### Installiertes Playwright

```powershell
npm.cmd ls @playwright/test --depth=0
```

Ein Eintrag `@playwright/test@…` bestätigt die Paketinstallation. Vor dem Browserlauf brauchst du auch Chromium. [Playwright und Chromium einrichten](playwright.md)

### Lokales Backend

```powershell
Test-Path -LiteralPath 'server/tasks.mjs' -PathType Leaf
```

`True` bestätigt, dass die Serverdatei vorhanden ist. Bei `False` [lege das REST-Backend an](vue-rest-crud.md#nötig-lokales-rest-backend-anlegen).

### Vite-Proxy zur Test-API

```powershell
Select-String -LiteralPath 'vite.config.ts' -Pattern 'TASKS_API_TARGET' -SimpleMatch -Quiet
```

`True` bestätigt, dass die Proxy-Konfiguration den Namen der Variable für das Test-Backend enthält. Bei `False` oder fehlender Datei [richte den Vite-Proxy ein](vue-rest-crud.md#nötig-vite-proxy-für-api-anfragen-setzen).

### Aufgabenformular

```powershell
Test-Path -LiteralPath 'src/components/TaskForm.vue' -PathType Leaf
```

`True` bestätigt, dass die Formularkomponente vorhanden ist. Bei `False` [erstelle das Aufgabenformular](vue-listen-und-formulare.md#nötig-ein-formular-für-anlegen-und-bearbeiten-schreiben) und verbinde es mit der Aufgabenseite wie im selben Kapitel beschrieben.

### Suche für das Wiederfinden der Testaufgabe

```powershell
Test-Path -LiteralPath 'src/composables/useTaskQuery.ts' -PathType Leaf
```

`True` bestätigt, dass die Suchlogik vorhanden ist. Bei `False` [implementiere die Suche](vue-listen-und-formulare.md#nötig-debouncing-statusfilter-und-pagination-umsetzen) und binde sie in die Aufgabenseite ein.

## [nötig] E2E-Testordner anlegen

```powershell
New-Item -ItemType Directory -Force -Path 'e2e' | Out-Null
```

In diesem Ordner legst du den Browsertest an.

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

Playwright sollte `1 passed` melden. Falls ein Testserver wegen eines belegten Ports scheitert, prüfe, ob noch eine eigene Testinstanz auf Port `3002` oder `4174` läuft. Beende diese Instanz und wiederhole den Test. Die Testdateien, Konfiguration und das aktualisierte `package-lock.json` gehören in den Test-Commit. Weiter mit dem [Produktionsbuild der Aufgabenliste](vue-aufgabenliste-build.md).
