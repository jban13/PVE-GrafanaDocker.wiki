# Sicherheit

## Mindestmaßnahmen

- Standardpasswörter sofort ändern.
- Grafana nicht ungeschützt ins Internet stellen.
- Nur benötigte Ports freigeben.
- LXC und Docker regelmäßig aktualisieren.
- Secrets nicht in Git oder im Wiki speichern.
- Berechtigungen von eingebundenen Verzeichnissen begrenzen.
- Docker Socket nur einbinden, wenn dies zwingend erforderlich ist.

## Zugangsdaten

- Verwende eine lokale `.env`-Datei oder einen geeigneten Secret-Mechanismus.
- Committe nur eine `.env.example` ohne echte Zugangsdaten.
- Ergänze `.env` in `.gitignore`.

Beispiel:

```gitignore
.env
*.secret
secrets/
```

## Netzwerk

- Interne Dienste möglichst nur im Docker-Netzwerk erreichbar machen.
- Externen Zugriff über Firewall oder Reverse Proxy begrenzen.
- Für externe Zugriffe TLS verwenden.
- Administrationsoberflächen nicht direkt veröffentlichen.

## LXC

- Unprivilegierten LXC bevorzugen, sofern die getestete Konfiguration dies unterstützt.
- Nur notwendige LXC-Funktionen aktivieren.
- Keine unnötigen Host-Verzeichnisse einbinden.

## Aktualisierungen

- Vor Updates Backup erstellen.
- Image-Versionen kontrolliert aktualisieren.
- Nach Updates Healthchecks und Datenquellen testen.
