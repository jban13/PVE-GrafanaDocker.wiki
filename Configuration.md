# Konfiguration

## Grundsatz

Dokumentiere für jede Einstellung:

- Dateiname und Pfad
- Variable oder Schlüssel
- Standardwert
- Bedeutung
- erforderlicher Neustart

## Umgebungsvariablen

Falls das Projekt eine `.env`-Datei verwendet, können dort beispielsweise folgende Werte liegen:

```dotenv
TZ=Europe/Berlin
GRAFANA_PORT=3000
PROMETHEUS_PORT=9090
LOKI_PORT=3100
```

> [!NOTE]
> Die gezeigten Variablen sind Beispiele. Verwende nur Variablen, die von der Compose-Datei tatsächlich ausgewertet werden.

## Grafana

Dokumentiere:

- Administrator-Benutzer
- Passwortverwaltung
- Datenquellen
- Provisioning
- Dashboards
- Plugins
- Zeitzone

## Prometheus

Dokumentiere:

- Pfad zu `prometheus.yml`
- Scrape-Targets
- Scrape-Intervall
- Aufbewahrungszeit
- Speicherpfad oder Volume

Nach einer Änderung:

```bash
docker compose restart prometheus
```

## Loki

Dokumentiere:

- Konfigurationsdatei
- Aufbewahrungszeit
- Speicherpfad
- Limits
- Erreichbarkeit aus dem Docker-Netzwerk

## Promtail

Dokumentiere, sofern eingesetzt:

- eingelesene Logpfade
- Labels
- Loki-Zieladresse
- benötigte Dateiberechtigungen

## Docker Compose

Prüfe:

- feste Image-Tags statt unkontrolliertem `latest`
- Restart-Policy
- veröffentlichte Ports
- Volumes
- Netzwerke
- Healthchecks
