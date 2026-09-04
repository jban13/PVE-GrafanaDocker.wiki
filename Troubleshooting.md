# Fehlerbehebung

## Vorgehensweise

1. Fehlerbild notieren.
2. Containerstatus prüfen.
3. Logs des betroffenen Dienstes lesen.
4. Netzwerk, Speicher und Rechte prüfen.
5. Nur eine Änderung gleichzeitig durchführen.

## Allgemeine Diagnose

```bash
docker compose ps
docker compose logs --tail=200
df -h
free -h
ip address
ss -tulpn
```

## Docker startet im LXC nicht

```bash
systemctl status docker
journalctl -u docker --no-pager -n 200
docker info
```

Prüfe:

- Nesting und erforderliche LXC-Funktionen
- verfügbaren Speicherplatz
- Storage-Treiber
- Kernel- und Berechtigungsfehler

## Grafana ist nicht erreichbar

```bash
docker compose ps grafana
docker compose logs --tail=200 grafana
curl -I http://localhost:3000
ss -tulpn | grep 3000
```

Prüfe:

- tatsächliche Portzuordnung
- Firewall
- Containerstatus
- falsche IP-Adresse

## Prometheus-Target ist DOWN

Prüfe:

- Zieladresse und Port
- DNS-Auflösung
- Firewall
- Erreichbarkeit aus dem Prometheus-Container
- Syntax der Prometheus-Konfiguration

```bash
docker compose logs --tail=200 prometheus
```

## Loki erhält keine Logs

Prüfe:

- Promtail- oder Agent-Logs
- Loki-Erreichbarkeit
- eingebundene Logpfade
- Dateirechte
- Labels und Filter

```bash
docker compose logs --tail=200 loki
docker compose logs --tail=200 promtail
```

## Container startet wiederholt neu

```bash
docker compose ps
docker inspect CONTAINERNAME
docker logs --tail=200 CONTAINERNAME
```

Häufige Ursachen:

- fehlerhafte Konfiguration
- fehlende Dateien
- falsche Dateirechte
- Port bereits belegt
- zu wenig Arbeitsspeicher
- beschädigtes oder nicht schreibbares Volume

## Informationen für einen Issue

- PVE-Version
- LXC-Distribution und Version
- privilegiert oder unprivilegiert
- Docker- und Compose-Version
- Commit oder Release des Repositorys
- relevante Logs ohne Zugangsdaten
- genaue Schritte zur Reproduktion
