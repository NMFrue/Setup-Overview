# Pinia installieren

Installiere Pinia für gemeinsam verwendeten Zustand in deinem Vue-3-Projekt.

## dependencies.

### Vue 3 in der Projektdatei

```powershell
npm.cmd pkg get dependencies.vue devDependencies.vue
```

Eine Versionsangabe für Vue 3, etwa `^3.5.0`, bestätigt den Eintrag in `package.json`. `npm install` installiert die vorhandenen Projektpakete zusammen mit Pinia. Falls der Eintrag fehlt, öffne PowerShell im Projektordner oder [richte Vue 3 ein](vue-js-3-windows.md).

## [nötig] Pinia installieren #pinia-installieren

Falls der Entwicklungsserver läuft, beende ihn mit `Strg+C`.

```powershell
npm.cmd install pinia @vue/devtools-api
```

Pinia 4 braucht `@vue/devtools-api` als Peer-Abhängigkeit. Bei einem Downloadfehler prüfe [npm-Registry und Cache-Zugriff](vue-js-3-windows.md#skippable-registry-verbindung-bei-einem-downloadfehler-prüfen). [Pinia-Dokumentation](https://pinia.vuejs.org/getting-started.html#installation)

## [nötig] Installiertes Paket prüfen

```powershell
npm.cmd ls pinia --depth=0
```

Ein Eintrag `pinia@…` bestätigt die Installation. Falls er fehlt, springe zu [Pinia installieren](#nötig-pinia-installieren-pinia-installieren). Die Verwendung im Übungsprojekt zeigt das [Kapitel zu gemeinsamem Zustand](vue-aufgabenliste-pinia.md).
