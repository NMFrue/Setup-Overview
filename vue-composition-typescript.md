# TypeScript in einem Vue-3-Projekt prüfen

Prüfe, ob die TypeScript-Variante deines Vue-Grundprojekts bereit ist. In einer Vue-Komponente verwendest du die Composition API mit TypeScript im Block `<script setup lang="ts">`.

## dependencies.

### npm-Skript für den Typcheck

```powershell
npm.cmd pkg get scripts.type-check
```

Die TypeScript-Variante von `create-vue` gibt `"vue-tsc --build"` aus. Bei `{}` oder einem Fehler prüfe den Projektordner und den Eintrag `scripts.type-check` in `package.json`. Wenn du noch kein TypeScript-Projekt angelegt hast, wähle die TypeScript-Variante im Vue-Setup. [Vue-3-Projekt erstellen](vue-js-3-windows.md#nötig-vue-3-projekt-erstellen-grundprojekt)

### Installiertes Vue-Typprüfwerkzeug

```powershell
npm.cmd ls vue-tsc --depth=0
```

Ein Eintrag `vue-tsc@…` bestätigt, dass das Typprüfwerkzeug installiert ist. Falls der Eintrag fehlt, springe zur [Paketinstallation](vue-js-3-windows.md#nötig-pakete-installieren-pakete).

## [nötig] TypeScript prüfen #typcheck

```powershell
npm.cmd run type-check
```

Der Typcheck sollte ohne Fehler enden. Falls das Skript fehlt, prüfe, ob du PowerShell im Vue-Projektordner geöffnet und bei der Erstellung die TypeScript-Variante gewählt hast. [Zielordner prüfen](vue-js-3-windows.md#nötig-zielordner-prüfen-zielordner)
