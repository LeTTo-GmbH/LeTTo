# Setup-Service: Gelöschte Schulen

Aufruf: Menü **Verwaltung → Gelöschte Schulen** auf der [Hauptseite](../Hauptseite/index.md). Die Seite ist nur für den
Administrator des Setup-Service.

Beim [Löschen einer Schule](../Schul-Umzug/index.md#lebenslauf-einer-schule) wird sie nur aus der Konfiguration entfernt,
ihre Daten bleiben erhalten. Auf dieser Seite stehen die Reste solcher Schulen. **Endgültig löschen** entfernt sie wirklich.

## Was als Rest gilt

Die Seite listet jedes Kürzel, zu dem noch Daten vorhanden sind, aber keine Schule in der Konfiguration (`.env`) steht:

* eine als gelöscht vermerkte Schule (Eintrag unter `storage/setup/geloescht`),
* eine Datenbank `letto_<kürzel>`, die zu keiner Schule gehört,
* Ordner des Kürzels bei Schülerfotos, Projekten oder Kennlinien.

Je Eintrag zeigt die Seite die Datenbank mit Größe sowie die vorhandenen Bereiche mit Ordner, Größe und Dateianzahl:
Schülerfotos, Projekte (Schülerabgaben), Kennlinien, öffentliche Dateien, Plugin-Dateien und Logs. Das Feld **Gesamt** nennt die
Summe.

Die Liste kann auch Kürzel enthalten, die nie als Schule gedacht waren (zum Beispiel eine Test-Datenbank). Jeder Eintrag wird
nur mit eingetipptem Kürzel gelöscht, prüfen Sie ihn vorher.

## Endgültig löschen

1. In der Karte der Schule das **Kürzel zur Bestätigung eintippen**.
2. **Endgültig löschen** wählen und die Rückfrage bestätigen.
3. Die [Befehlsausgabe](../Befehlsausgabe/index.md) zeigt, was entfernt wurde.

Entfernt werden die Datenbank der Schule, die Schülerfotos, die Projekte, die Kennlinien, die öffentlichen Dateien, die
Plugin-Dateien, die Logs und der Vermerk. **Das kann nicht rückgängig gemacht werden.** Erstellen Sie vorher bei Bedarf einen
[Export](../Schul-Umzug/index.md) oder einen Dump.

**Bilder werden nie gelöscht.** Der Bilderpool `storage/images` gehört allen Schulen gemeinsam, ein Bild kann auch in anderen
Schulen vorkommen. Die Ausgabe weist darauf hin. Nicht mehr benutzte Bilder werden später durch eine eigene Bereinigung
gefunden.

Daten im gemeinsamen Mongo- und Redis-Server und im gemeinsamen Data-Service entfernt die Funktion nicht.

## Buttons oben

| Button | Wirkung |
|---|---|
| Zurück | in der Kopfzeile: zurück zur Hauptseite |
| Aktualisieren | lädt die Liste neu |

## siehe auch

* [Schule auf einen anderen Server umziehen](../Schul-Umzug/index.md), dort der Lebenslauf: Stilllegen, Löschen, Endgültig löschen
* [Schulen](../Schulen/index.md)

Zurück zur Übersicht: [Setup-Service](../index.md)
