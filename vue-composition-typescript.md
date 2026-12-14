# TypeScript in einem Vue-3-Projekt prüfen

Prüfe, ob die TypeScript-Variante deines Vue-Grundprojekts bereit ist. In einer Vue-Komponente verwendest du die Composition API mit TypeScript im Block `<script setup lang="ts">`.

## dependencies.

### Vue-Grundprojekt mit TypeScript

```powershell
Test-Path -LiteralPath 'src/main.ts' -PathType Leaf
```

`True` bestätigt, dass der TypeScript-Einstiegspunkt im aktuellen Projektordner liegt. Bei `False` prüfe zuerst den geöffneten Ordner. Lege bei Bedarf ein Grundprojekt an und wähle dabei die TypeScript-Variante. [Vue-3-Projekt erstellen](vue-js-3-windows.md#nötig-vue-3-projekt-erstellen-grundprojekt)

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
