# Produktionsbuild der Aufgabenliste mit API prüfen

Prüfe, ob die gebaute Aufgabenliste vom lokalen Backend laden kann.

## dependencies.

### Erzeugter Produktionsbuild

```powershell
Test-Path -LiteralPath 'dist/index.html' -PathType Leaf
```

`True` bestätigt, dass der gebaute Einstiegspunkt vorhanden ist. Bei `False` [erzeuge den Vite-Produktionsbuild](vite-produktionsbuild.md#nötig-produktionsbuild-erzeugen-build).

## [nötig] Übungs-API für die Vorschau bereitstellen

Falls die API bereits auf Port `3001` läuft, verwende diesen Prozess weiter. Andernfalls starte ihn mit folgendem Befehl.

```powershell
npm.cmd run api
```

Falls npm beim Start meldet, dass `scripts.api` fehlt, folge der [Anleitung zur REST-API](vue-rest-crud.md#nötig-ordner-für-api-und-vue-logik-anlegen).

Warte auf `Aufgaben-API auf http://127.0.0.1:3001/api/tasks` und lass das Fenster geöffnet. Öffne eine zweite PowerShell im Projektordner und [starte die Vite-Vorschau](vite-produktionsbuild.md#depends-on-vorschau-produktionsbuild-im-browser-aufrufen). Die Aufgabenseite sollte Daten von der API laden. Wenn du auch die Navigation eingerichtet hast, rufe anschließend direkt `/info` auf. Für die lokale Vorschau übernimmt Vite den API-Proxy aus `server.proxy`. [Vite-Vorschau](https://vite.dev/config/preview-options#preview-proxy)

Bei einer späteren Bereitstellung leite `/api/*` an das Backend weiter. Wenn du Vue Router im HTML5-Modus verwendest, liefere für App-Routen wie `/info` die `index.html` aus. [Vue Router im HTML5-Modus](https://router.vuejs.org/guide/essentials/history-mode.html)
