# Wiki mit GitHub Desktop hochladen

## Wichtig

Ein GitHub-Wiki ist ein eigenes Git-Repository. Seine Adresse endet auf:

```text
https://github.com/jban13/PVE-GrafanaDocker.wiki.git
```

Vor dem Klonen muss im Wiki des Hauptrepositorys mindestens eine Seite erstellt und gespeichert worden sein.

## Schritt 1: Wiki aktivieren

1. Hauptrepository auf GitHub öffnen.
2. **Settings** öffnen.
3. Unter **Features** die Option **Wikis** aktivieren.
4. Den Reiter **Wiki** öffnen.
5. Eine erste Seite mit dem Namen `Home` erstellen und speichern.

## Schritt 2: Wiki in GitHub Desktop klonen

1. GitHub Desktop öffnen.
2. **File > Clone repository** auswählen.
3. Zum Reiter **URL** wechseln.
4. Folgende URL eintragen:

```text
https://github.com/jban13/PVE-GrafanaDocker.wiki.git
```

5. Einen lokalen Speicherort auswählen.
6. **Clone** anklicken.

Falls das Wiki nicht in der normalen Repository-Liste erscheint, ist das Klonen über den Reiter **URL** der zuverlässige Weg.

## Schritt 3: Dateien kopieren

1. Diese ZIP-Datei entpacken.
2. Alle `.md`-Dateien aus dem Ordner `PVE-GrafanaDocker-Wiki` kopieren.
3. Die Dateien in den von GitHub Desktop geklonten Wiki-Ordner einfügen.
4. Die bereits vorhandene `Home.md` ersetzen.
5. `UPLOAD-MIT-GITHUB-DESKTOP.md` nicht zwingend ins Wiki übernehmen. Sie dient nur als Anleitung.

## Schritt 4: Änderungen veröffentlichen

1. Zu GitHub Desktop wechseln.
2. Änderungen links kontrollieren.
3. Als Summary beispielsweise eingeben:

```text
Add initial project wiki
```

4. **Commit to master** oder **Commit to main** anklicken.
5. **Push origin** anklicken.
6. Das Wiki im Browser neu laden.

## Schritt 5: Wiki prüfen

- Startseite wird angezeigt.
- Seitenleiste ist sichtbar.
- Alle Links funktionieren.
- Codeblöcke werden korrekt dargestellt.
- Platzhalter wurden angepasst.
- Es wurden keine Secrets veröffentlicht.

## Spätere Bearbeitung

1. Wiki-Repository in GitHub Desktop auswählen.
2. **Fetch origin** beziehungsweise **Pull origin** ausführen.
3. Markdown-Dateien lokal bearbeiten.
4. Änderungen committen.
5. **Push origin** ausführen.
