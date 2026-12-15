# Vue-Ordnerstruktur anlegen

Lege `src/` und die zehn Unterordner für dein Vue-Projekt an.

## dependencies.

### PowerShell im Projektordner

Öffne PowerShell im Ordner, in dem `src/` liegen soll.

```powershell
Get-Location
```

Die Ausgabe sollte den gewünschten Projektordner zeigen. Wenn sie auf einen anderen Ordner zeigt, öffne den Projektordner im Datei-Explorer, tippe `powershell` in die Adressleiste und drücke Enter. Wiederhole die Prüfung in diesem Fenster.

## [nötig] Ordnerstruktur anlegen

```powershell
New-Item -ItemType Directory -Force -Path 'src', 'src/components', 'src/views', 'src/features', 'src/composables', 'src/services', 'src/stores', 'src/router', 'src/types', 'src/utils', 'src/assets' | Out-Null
```

Der Befehl ergänzt die fehlenden Ordner im Projektordner. In `src/` sollten danach die zehn genannten Unterordner sichtbar sein.

Erklährung:
    - components/
        - Wiederverwendbare UI-Komponenten
    - views/
        - Seiten und Routenansichten
    - features/
        - Fachlich zusammengehörige Module
    - composables/
        - Wiederverwendbare Logik
    - services/
        - API-Kommunikation
    - stores/
        - Globales State Management
    - router/
        - Routing und Guards
    - types/
        - TypeScript-Typdefinitionen
    - utils/
        - Allgemeine Hilfsfunktionen
    - assets/
        - Styles und statische Ressourcen
