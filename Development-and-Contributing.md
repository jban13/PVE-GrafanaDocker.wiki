# Entwicklung und Mitwirkung

## Fehler melden

Vor dem Erstellen eines Issues:

1. Wiki und bekannte Probleme prüfen.
2. Aktuelle Projektversion testen.
3. relevante Logs sammeln.
4. Secrets und interne Daten entfernen.
5. reproduzierbare Schritte dokumentieren.

## Pull Requests

- Änderungen in einem eigenen Branch durchführen.
- Kleine, klar abgegrenzte Änderungen bevorzugen.
- Installations- und Updatepfad testen.
- Dokumentation anpassen.
- Keine Zugangsdaten committen.

## Commit-Nachrichten

Beispiele:

```text
Fix Docker installation on Debian 12
Add Loki retention configuration
Update troubleshooting documentation
```

## Dokumentationsstandard

- Kurze Abschnitte und klare Überschriften
- Befehle in Codeblöcken
- Erwartetes Ergebnis nach jedem wichtigen Schritt
- Warnhinweise vor destruktiven Befehlen
- Getestete Versionen mit angeben

## Testcheckliste

- Installation auf einem neuen LXC
- wiederholte Ausführung ohne unerwartete Schäden
- Neustart des LXC
- Neustart aller Container
- Erreichbarkeit aller vorgesehenen Dienste
- Persistenz nach Neustart
- Update und Rollback
