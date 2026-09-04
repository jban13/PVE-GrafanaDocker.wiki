# Backup und Wiederherstellung

## Zu sichernde Bestandteile

- Compose-Datei
- `.env`-Datei
- Komponenten-Konfigurationen
- Grafana-Provisioning und exportierte Dashboards
- Docker-Volumes oder eingebundene Datenverzeichnisse
- LXC-Konfiguration

## Schritt 1: Speicherorte ermitteln

```bash
docker compose config
docker volume ls
docker inspect grafana
```

Passe den Containernamen bei Bedarf an.

## Schritt 2: Konsistentes Backup erstellen

Für ein konsistentes Dateibackup sollten schreibende Dienste kontrolliert gestoppt werden:

```bash
docker compose stop
```

Sichere anschließend alle Konfigurationen und persistenten Daten. Starte die Dienste danach wieder:

```bash
docker compose start
```

## Proxmox-Backup

Ein Proxmox-Backup des gesamten LXC ist eine einfache zusätzliche Sicherung. Für besonders wichtige Konfigurationen und Dashboards sollte zusätzlich ein separates Backup vorhanden sein.

## Wiederherstellung

1. Ziel-LXC vorbereiten.
2. Docker und Docker Compose installieren.
3. Repository und Konfiguration wiederherstellen.
4. Persistente Daten zurückspielen.
5. Dateirechte prüfen.
6. Dienste starten.
7. Grafana, Prometheus und Loki testen.

```bash
docker compose up -d
docker compose ps
```

## Wiederherstellung testen

- Anmeldung in Grafana möglich
- Dashboards vorhanden
- Prometheus-Abfragen liefern Daten
- Loki-Abfragen liefern Logs
- Container zeigen keine kritischen Fehler
