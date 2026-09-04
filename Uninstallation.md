# Deinstallation

## Vorgehensweise

1. Backup erstellen.
2. Datenbedarf klären.
3. Dienste stoppen.
4. Container entfernen.
5. Volumes nur bei ausdrücklichem Wunsch löschen.
6. verbleibende Dateien prüfen.

## Dienste stoppen

```bash
docker compose stop
```

## Container und Compose-Netzwerke entfernen

```bash
docker compose down
```

Persistente Volumes bleiben dabei normalerweise erhalten.

## Container einschließlich Volumes entfernen

> [!CAUTION]
> Der folgende Befehl kann sämtliche persistenten Grafana-, Prometheus- und Loki-Daten löschen. Erstelle vorher ein geprüftes Backup.

```bash
docker compose down --volumes
```

## Projektdateien entfernen

Entferne das Projektverzeichnis erst, wenn Konfiguration und Backups geprüft wurden.

## Docker vollständig entfernen

Die vollständige Entfernung von Docker ist distributionsabhängig und kann andere Anwendungen betreffen. Führe sie nur aus, wenn im LXC keine weiteren Docker-Stacks verwendet werden.

## Abschlussprüfung

```bash
docker ps -a
docker volume ls
docker network ls
ss -tulpn
```
