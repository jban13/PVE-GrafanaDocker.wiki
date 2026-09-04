# Voraussetzungen

## Getestete Umgebung

Ergänze hier die tatsächlich getesteten Versionen:

- Proxmox VE: `9.`
- LXC-Betriebssystem: `Debian 13`
- CPU-Architektur: `ARM64`
- Docker: `[VERSION EINTRAGEN]`
- Docker Compose: `[VERSION EINTRAGEN]`

## Empfohlene LXC-Ressourcen

Die tatsächlichen Anforderungen hängen von Anzahl, Aufbewahrungszeit und Umfang der erfassten Daten ab.

- CPU: mindestens 2 Kerne
- Arbeitsspeicher: mindestens 4 GB
- Datenträger: mindestens 20 GB
- Netzwerk: statische IP-Adresse empfohlen
- DNS- und Internetzugriff während der Installation

## Erforderliche Zugriffe

- Root- oder sudo-Zugriff im LXC
- Zugriff auf das Proxmox-Webinterface
- Zugriff auf GitHub zum Herunterladen des Repositorys
- Freie Ports für die verwendeten Dienste

## Typische Ports

Prüfe die tatsächlichen Portzuordnungen in der Compose-Datei.

- Grafana: `3000/tcp`
- Prometheus: `9090/tcp`
- Loki: `3100/tcp`

> [!NOTE]
> Nicht jeder Port muss außerhalb des Docker-Netzwerks erreichbar sein. Veröffentliche nur Dienste, die tatsächlich benötigt werden.

## Vorabprüfung

```bash
ip address
ip route
getent hosts github.com
```

Erwartung:

- Der LXC besitzt eine gültige IP-Adresse.
- Ein Standardgateway ist vorhanden.
- Die Namensauflösung funktioniert.
