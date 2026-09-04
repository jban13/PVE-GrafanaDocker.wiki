# Architektur

## Übersicht

```text
Proxmox VE
└── Linux LXC
    └── Docker
        ├── Grafana
        ├── Prometheus
        ├── Loki
        └── Promtail, sofern konfiguriert
```

## Aufgaben der Komponenten

- **Grafana:** Visualisierung von Metriken und Logs.
- **Prometheus:** Erfasst und speichert zeitbasierte Metriken.
- **Loki:** Speichert und durchsucht Logdaten.
- **Promtail:** Liest lokale Logs und sendet sie an Loki.
- **Docker Compose:** Definiert Dienste, Netzwerke, Ports und Volumes.

## Datenfluss

```text
Metrikquelle -> Prometheus -> Grafana
Logdateien   -> Promtail   -> Loki -> Grafana
```

## Persistente Daten

Prüfe in der Compose-Datei, ob benannte Docker-Volumes oder Host-Verzeichnisse verwendet werden. Dokumentiere hier anschließend:

- Grafana-Daten: `[PFAD ODER VOLUME]`
- Prometheus-Daten: `[PFAD ODER VOLUME]`
- Loki-Daten: `[PFAD ODER VOLUME]`
- Konfiguration: `[PFAD]`

## Netzwerk

Dokumentiere hier:

- Name des Docker-Netzwerks
- Veröffentlichte Ports
- Nur intern erreichbare Dienste
- Firewall- oder Reverse-Proxy-Regeln
