# Erste Schritte in Grafana

## Schritt 1: Grafana öffnen

```text
http://IP-DES-LXC:3000
```

## Schritt 2: Anmelden

- Verwende die bei der Installation festgelegten Zugangsdaten.
- Ändere vorhandene Standardpasswörter sofort.

## Schritt 3: Prometheus prüfen

1. **Connections** öffnen.
2. Prometheus-Datenquelle auswählen.
3. Verbindung testen.
4. **Explore** öffnen.
5. Eine vorhandene Metrik auswählen.

Einfache PromQL-Testabfrage:

```promql
up
```

## Schritt 4: Loki prüfen

1. Loki-Datenquelle auswählen.
2. Verbindung testen.
3. **Explore** öffnen.
4. Vorhandene Labels auswählen.

Beispiel für eine LogQL-Abfrage:

```logql
{job=~".+"}
```

## Schritt 5: Dashboard verwenden

- Mitgeliefertes Dashboard öffnen oder importieren.
- Zeitraum rechts oben kontrollieren.
- Datenquelle auswählen.
- Panels auf fehlende Daten oder Fehler prüfen.

## Schritt 6: Dashboard sichern

Exportiere wichtige eigene Dashboards zusätzlich als JSON und sichere sie außerhalb des LXC.
