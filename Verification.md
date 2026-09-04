# Installation prüfen

## Vorgehensweise

1. Docker prüfen.
2. Containerstatus prüfen.
3. Protokolle kontrollieren.
4. HTTP-Endpunkte testen.
5. Datenquellen in Grafana testen.

## Docker prüfen

```bash
docker version
docker compose version
docker info
```

## Container prüfen

Im Projektverzeichnis:

```bash
docker compose ps
```

## Logs prüfen

```bash
docker compose logs --tail=100
```

Für einen einzelnen Dienst:

```bash
docker compose logs --tail=100 grafana
```

## Grafana prüfen

```bash
curl -I http://localhost:3000
```

## Prometheus prüfen

```bash
curl http://localhost:9090/-/healthy
```

## Loki prüfen

```bash
curl http://localhost:3100/ready
```

> [!NOTE]
> Passe Ports und Dienstnamen an die tatsächliche Compose-Konfiguration an.

## Grafana-Datenquellen prüfen

1. Grafana öffnen.
2. Zu **Connections** oder **Data sources** wechseln.
3. Prometheus auswählen.
4. **Save & test** ausführen.
5. Loki auswählen.
6. **Save & test** ausführen.
