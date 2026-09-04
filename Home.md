# PVE-GrafanaDocker

Willkommen im Wiki von **PVE-GrafanaDocker**.

Dieses Projekt richtet einen Monitoring- und Logging-Stack in einem Linux-LXC unter Proxmox VE ein. Die Bereitstellung erfolgt mit Docker und Docker Compose.

## Enthaltene Komponenten

- Docker und Docker Compose
- Grafana zur Visualisierung
- Prometheus zur Erfassung und Speicherung von Metriken
- Loki zur Speicherung von Logs
- Promtail zur Weiterleitung von Logs, sofern im Projekt aktiviert

## Schnellstart

1. [Voraussetzungen](Requirements)
2. [LXC vorbereiten](LXC-Preparation)
3. [Installation durchführen](Installation)
4. [Konfiguration anpassen](Configuration)
5. [Installation prüfen](Verification)
6. [Erste Schritte in Grafana](First-Steps-in-Grafana)

## Wichtige Hinweise

> [!IMPORTANT]
> Prüfe vor der Installation die unterstützte Linux-Distribution, die LXC-Einstellungen und alle Konfigurationswerte im Repository.

> [!WARNING]
> Speichere Passwörter, API-Schlüssel und andere Geheimnisse niemals im öffentlichen Repository oder Wiki.

## Weiterführende Seiten

- [Architektur](Architecture)
- [Sicherheit](Security)
- [Updates](Updates)
- [Backup und Wiederherstellung](Backup-and-Restore)
- [Fehlerbehebung](Troubleshooting)
- [Bekannte Probleme](Known-Issues)
- [FAQ](FAQ)
