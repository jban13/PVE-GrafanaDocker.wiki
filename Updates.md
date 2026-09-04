# Updates

## Vorgehensweise

1. Backup erstellen.
2. Änderungen und Release-Hinweise prüfen.
3. Repository aktualisieren.
4. Images aktualisieren.
5. Dienste neu erstellen.
6. Funktion prüfen.

## Repository aktualisieren

```bash
cd /PFAD/ZU/PVE-GrafanaDocker
git status
git pull
```

Lokale Änderungen sollten vor `git pull` gesichert oder sauber committed werden.

## Docker Images aktualisieren

```bash
docker compose pull
docker compose up -d
docker compose ps
```

## Logs nach dem Update prüfen

```bash
docker compose logs --tail=100
```

## Nicht mehr benötigte Images

Zuerst nur anzeigen:

```bash
docker image ls
```

Bereinigung erst nach erfolgreicher Prüfung:

```bash
docker image prune
```

## Rollback

Dokumentiere für dein Projekt:

- vorherige Git-Version oder Git-Tag
- vorher verwendete Image-Tags
- wiederherzustellende Konfigurationsdateien
- benötigte Volumes und Backups

> [!WARNING]
> Datenbank- oder Speicherformatänderungen können ein einfaches Downgrade verhindern. Prüfe vor Updates die Hinweise der verwendeten Komponenten.
