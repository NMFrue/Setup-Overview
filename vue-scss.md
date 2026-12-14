# Sass für SCSS in Vite installieren

Sass kompiliert SCSS zu CSS. Vite verarbeitet importierte SCSS-Dateien beim Start und beim Build. [Vite und CSS-Präprozessoren](https://vite.dev/guide/features.html#css-pre-processors)

## dependencies.

### Vite in der Projektdatei

```powershell
npm.cmd pkg get dependencies.vite devDependencies.vite
```

Eine Versionsangabe bestätigt, dass Vite in `package.json` eingetragen ist. `npm install` installiert die vorhandenen Projektpakete zusammen mit Sass. Falls der Eintrag fehlt, öffne PowerShell im Projektordner oder [richte ein Grundprojekt mit Vite ein](vue-js-3-windows.md).

## [nötig] Sass installieren #sass-installieren

Falls der Entwicklungsserver läuft, beende ihn mit `Strg+C`.

```powershell
npm.cmd install --save-dev sass
```

Bei einem Downloadfehler prüfe [npm-Registry und Cache-Zugriff](vue-js-3-windows.md#skippable-registry-verbindung-bei-einem-downloadfehler-prüfen).

## [nötig] Installiertes Paket prüfen

```powershell
npm.cmd ls sass --depth=0
```

Ein Eintrag `sass@…` bestätigt die Installation. Falls er fehlt, springe zu [Sass installieren](#nötig-sass-installieren-sass-installieren). Die Verwendung im Übungsprojekt zeigt das [SCSS-Kapitel](vue-aufgabenliste-scss.md).
