# Häufig gestellte Fragen

## Funktioniert das Projekt in einem unprivilegierten LXC?

Dokumentiere hier die tatsächlich getestete Betriebsart. Ein unprivilegierter LXC ist aus Sicherheitsgründen zu bevorzugen, kann aber zusätzliche Konfiguration erfordern.

## Welche PVE-Versionen werden unterstützt?

Trage unter [Voraussetzungen](Requirements) alle getesteten Versionen ein.

## Wo werden die Daten gespeichert?

Die Speicherorte ergeben sich aus den Volumes und Bind Mounts der Compose-Datei. Eine Übersicht sollte unter [Architektur](Architecture) ergänzt werden.

## Wie öffne ich Grafana?

Standardmäßig häufig über:

```text
http://IP-DES-LXC:3000
```

Prüfe den tatsächlichen Port in der Compose-Datei.

## Wie füge ich ein Prometheus-Target hinzu?

1. Prometheus-Konfigurationsdatei öffnen.
2. Target im passenden `scrape_configs`-Abschnitt ergänzen.
3. Syntax prüfen.
4. Prometheus neu laden oder neu starten.
5. Targetstatus in Prometheus prüfen.

## Wie sichere ich Grafana-Dashboards?

- Dashboards als JSON exportieren.
- Provisioning-Dateien sichern.
- Persistentes Grafana-Volume sichern.

## Kann ich einzelne Komponenten deaktivieren?

Das hängt von der Compose-Struktur und den Abhängigkeiten ab. Prüfe vor Änderungen insbesondere Datenquellen, Netzwerke und `depends_on`-Einträge.

## Wie ändere ich die Aufbewahrungszeit?

Passe die Retention-Einstellungen der jeweiligen Komponente an. Prüfe vorher Speicherbedarf, vorhandene Daten und die zur eingesetzten Version passende Konfigurationssyntax.

## Wo melde ich Fehler?

Erstelle im Repository ein GitHub Issue und füge die unter [Fehlerbehebung](Troubleshooting) genannten Diagnoseinformationen hinzu. Entferne vorher Passwörter, Token und interne Adressen.
