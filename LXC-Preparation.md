# LXC vorbereiten

## Vorgehensweise

1. LXC erstellen.
2. Ressourcen zuweisen.
3. Netzwerk konfigurieren.
4. erforderliche LXC-Funktionen aktivieren.
5. Container starten und testen.

## Schritt 1: LXC erstellen

Erstelle in Proxmox VE einen Linux-LXC mit der vom Projekt unterstützten Distribution.

Empfehlungen:

- Eindeutiger Hostname
- Statische IP-Adresse
- Ausreichend Speicherplatz für Metriken und Logs
- Automatischer Start nur bei Bedarf

## Schritt 2: Ressourcen zuweisen

Als Ausgangspunkt:

- 2 CPU-Kerne
- 4 GB RAM
- 20 GB Speicher

Passe diese Werte an die Datenmenge und Aufbewahrungszeit an.

## Schritt 3: LXC-Funktionen prüfen

Docker in einem LXC kann zusätzliche Einstellungen benötigen. Prüfe insbesondere:

- Nesting
- Keyctl
- unprivilegierter oder privilegierter Betrieb
- verwendeter Storage-Treiber

> [!IMPORTANT]
> Dokumentiere hier die Einstellungen, mit denen das Projekt tatsächlich getestet wurde. Verwende nur die notwendigen Berechtigungen.

## Schritt 4: Container aktualisieren

Für Debian oder Ubuntu:

```bash
apt update
apt upgrade -y
```

## Schritt 5: Netzwerk prüfen

```bash
ip address
ip route
getent hosts github.com
```

## Schritt 6: Uhrzeit prüfen

```bash
date
timedatectl
```

Eine korrekte Uhrzeit ist für Metriken, Logs und Zertifikate wichtig.
