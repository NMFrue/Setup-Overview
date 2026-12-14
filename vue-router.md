# Vue Router installieren

Installiere Vue Router im Ordner deines Vue-3-Projekts.

## dependencies.

### Vue 3 in der Projektdatei

```powershell
npm.cmd pkg get dependencies.vue devDependencies.vue
```

Eine Versionsangabe für Vue 3, etwa `^3.5.0`, bestätigt, dass Vue in `package.json` eingetragen ist. `npm install` installiert die vorhandenen Projektpakete zusammen mit Vue Router. Falls der Eintrag fehlt, öffne PowerShell im Projektordner oder [richte Vue 3 ein](vue-js-3-windows.md).

## [nötig] Vue Router installieren #router-installieren

Falls der Entwicklungsserver läuft, beende ihn mit `Strg+C`.

```powershell
npm.cmd install vue-router
```

Bei einem Downloadfehler prüfe [npm-Registry und Cache-Zugriff](vue-js-3-windows.md#skippable-registry-verbindung-bei-einem-downloadfehler-prüfen).

## [nötig] Installiertes Paket prüfen

```powershell
npm.cmd ls vue-router --depth=0
```

Ein Eintrag `vue-router@…` bestätigt die Installation. Falls er fehlt, springe zu [Vue Router installieren](#nötig-vue-router-installieren-router-installieren). Die Verwendung im Übungsprojekt zeigt das [Kapitel zur Navigation](vue-aufgabenliste-routing.md).
