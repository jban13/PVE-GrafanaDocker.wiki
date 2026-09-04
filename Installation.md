# Installation

## Vorgehensweise

1. LXC vorbereiten.
2. Repository herunterladen.
3. Dateien und Variablen prüfen.
4. Installationsskript ausführen.
5. Dienste prüfen.

## Schritt 1: Voraussetzungen prüfen

Arbeite zuerst die Seiten [Voraussetzungen](Requirements) und [LXC vorbereiten](LXC-Preparation) durch.

## Schritt 2: Repository herunterladen

```bash
git clone https://github.com/jban13/PVE-GrafanaDocker.git
cd PVE-GrafanaDocker
```

Falls Git noch nicht vorhanden ist:

```bash
apt update
apt install -y git
```

## Schritt 3: Repository prüfen

```bash
find . -maxdepth 2 -type f -print
```

Prüfe insbesondere:

- Installationsskripte
- Compose-Datei
- `.env.example` oder andere Vorlagen
- Konfigurationsdateien für Prometheus, Loki und Grafana
- Dokumentierte Standardports

## Schritt 4: Konfiguration anpassen

Falls eine Beispiel-Umgebungsdatei vorhanden ist:

```bash
cp .env.example .env
nano .env
```

> [!WARNING]
> Die `.env`-Datei kann Zugangsdaten enthalten. Committe sie nicht in ein öffentliches Repository.

## Schritt 5: Installation starten

Führe das im Repository vorgesehene Installationsskript aus. Beispiel:

```bash
chmod +x ./install.sh
sudo ./install.sh
```

> [!IMPORTANT]
> Falls das Skript anders heißt, ersetze `install.sh` durch den tatsächlichen Dateinamen.

## Schritt 6: Dienste prüfen

```bash
docker version
docker compose version
docker compose ps
```

Alle vorgesehenen Dienste sollten laufen oder den Status `healthy` besitzen.

## Schritt 7: Weboberfläche öffnen

```text
http://IP-DES-LXC:3000
```

Ändere beim ersten Zugriff vorhandene Standardzugangsdaten.
