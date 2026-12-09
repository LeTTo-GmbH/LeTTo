# Setup-Service: Schule auf einen anderen Server umziehen

Eine Schule kann mit allen ihren Daten von einem Server auf einen anderen umziehen, zum Beispiel bei neuer Hardware, bei
der Zusammenlegung von Servern oder zur Fehlersuche auf einem Entwicklungsrechner. Der Umzug besteht aus drei
voneinander unabhängigen Teilen:

1. **Export** der Schuldaten in ein Paket am alten Server,
2. **Transfer** des Pakets auf den neuen Server (direkt von Server zu Server oder über den Browser),
3. **Import** des Pakets am neuen Server als neue Schule.

Die Daten des Exports sind nicht an die Lizenz gebunden. Die Lizenz zieht getrennt mit dem
[Lizenz-Umzug](../Lizenz-Umzug/index.md) um (siehe [Lizenz beim Umzug](#lizenz-beim-umzug)).

```text
alter Server                                   neuer Server
────────────                                   ────────────
Cockpit → Verwaltung → Export  ──Paket──►  Verwaltung → Schul-Transfer
(Paket + SHA-256-Datei)         Transfer      (Paket + Prüfsumme prüfen)
                                                  │
                                                  ▼
                                   Neue Schule → Aus Exportpaket anlegen
```

## 1. Export (alter Server)

Im [Cockpit der Schule](../Schulkonfiguration/index.md) im Tab **Verwaltung** in der Karte **Export für den Serverumzug**
den Button **Export starten** wählen (mit Rückfrage). Die Schule wird dafür kurz angehalten, damit der Datenbank-Dump
vollständig ist. Der Fortschritt erscheint in der [Befehlsausgabe](../Befehlsausgabe/index.md).

Das Paket liegt als `<schule>-export-<datum>-<uhrzeit>.zip` im Verzeichnis `/opt/letto/docker/storage/transfer`. Neben jedem Paket
liegt eine Datei `<paket>.zip.sha256` mit der **SHA-256-Prüfsumme** des Pakets (Format wie bei `sha256sum`).

| Inhalt im Paket | Beschreibung |
|---|---|
| `manifest.json` | Schule, Datenbank, Erzeugungszeitpunkt, Quellserver, Anzahl der Dateien und die übernehmbaren Einstellungen der Schule |
| `database/` | SQL-Dump der MySQL-Datenbank der Schule |
| `images/` | nur die Bilder, die die Schule tatsächlich verwendet (Bilder in Fragen und Beispielen), aus dem gemeinsamen Bilderpool `storage/images` |
| `photos/` | Schülerfotos der Schule |
| `projekte/` | Schüler-Abgaben (Projekte) der Schule |
| `kennlinien/` | Kennlinien der Schule |
| `public/` | öffentliche HTML-Dateien der Schule (ohne den Ordner `js`, den das System selbst erzeugt) |

**Nicht enthalten:** Passwörter, Zugangsdaten, Adressen, Domain, Betriebszustand und die Lizenz. Sie werden am neuen Server
neu vergeben.

Die vorhandenen Pakete der Schule stehen unter dem Button in einer Liste mit Dateiname, Größe, Zeitpunkt und
Prüfsumme. Je Paket gibt es **Download** (Browser-Download), **Zu Server senden** (siehe unten) und **Löschen**.

## 2. Transfer des Pakets

Das Paket muss im Verzeichnis `storage/transfer` des neuen Servers liegen. Dafür gibt es zwei Wege, die beide jedes
Teilstück und das fertige Paket mit SHA-256 prüfen. Ein Paket erscheint erst nach bestandener Prüfung in der Liste
des Zielservers, ein halb übertragenes Paket ist nie sichtbar.

### Direkter Transfer von Server zu Server

1. Am **neuen** Server unter **Verwaltung → [Schul-Transfer](../Schul-Transfer/index.md)** einen **Transfer-Schlüssel**
   erzeugen (Gültigkeit 1 bis 72 Stunden) und den angezeigten Text (`LTK-…`) kopieren. Er wird nur einmal angezeigt.
2. Am **alten** Server im Cockpit der Schule im Tab **Verwaltung** in der Karte **Export für den Serverumzug**
   den Schlüssel in das Feld **Direkter Transfer zum neuen Server** einfügen und beim Paket **Zu Server senden** wählen.
3. Der alte Server überträgt das Paket in Teilstücken von 8 MB. Die Ausgabe zeigt Prüfsumme, Fortschritt und am Ende die
   vom neuen Server bestätigte Prüfsumme. Nach einem Abbruch (zum Beispiel Verbindungsverlust) genügt es, den Vorgang
   erneut zu starten: er setzt an der Stelle fort, an der der Zielserver aufgehört hat.

Der alte Server muss den neuen Server über dessen Adresse im Internet erreichen können (HTTPS, Server-Name aus der
Konfiguration des neuen Servers). Der Schlüssel enthält diese Adresse. Der Transfer-Schlüssel gilt für **eine erfolgreiche
Übertragung**, läuft ab, wird nach zehn Fehlversuchen gesperrt und kann auf der Seite Schul-Transfer jederzeit widerrufen
werden. Ist auf dem neuen Server schon genau dieses Paket vorhanden (gleiche Prüfsumme), meldet die Übertragung Erfolg,
ohne etwas zu senden.

### Über den Browser

* **Download** am alten Server: im Cockpit beim Paket **Download** oder auf der Seite
  [Schul-Transfer](../Schul-Transfer/index.md) bei **Pakete auf diesem Server**. Die Prüfsummen-Datei `.sha256` liegt
  im Verzeichnis `storage/transfer` und kann über den [Explorer](../Explorer/index.md) geholt werden.
* **Upload** am neuen Server: auf der Seite [Schul-Transfer](../Schul-Transfer/index.md) in der Karte
  **Paket im Browser hochladen** das Paket und optional die `.sha256`-Datei wählen. Wird die Prüfsumme mitgegeben,
  vergleicht der Server sie am Ende mit der selbst berechneten Gesamtprüfsumme.

## 3. Import (neuer Server)

Auf der Hauptseite im Tab **Schulen** den Button **Schule hinzufügen** wählen. In der Karte **Aus Exportpaket anlegen** das
Paket wählen und die Schule anlegen (siehe [Neue Schule](../Schule-bearbeiten/index.md)). Das Setup legt die Schule an
und spielt ein:

* die Datenbank (über den normalen Dump-Import),
* die Bilder in den gemeinsamen Pool (vorhandene Bilder werden nie überschrieben, ein Bild ist durch seinen Inhalt eindeutig),
* Schülerfotos, Projekte, Kennlinien und öffentliche Dateien in die Ordner der Schule (vorhandene Dateien werden nicht überschrieben),
* die Einstellungen aus dem Manifest (zum Beispiel Speicher, Java-Optionen und Schalter). Adressen, Zugangsdaten, Lizenz,
  Betrieb und Domain werden **nicht** übernommen.

Fehlende Bilder (im Export als nicht gefunden vermerkt) und übersprungene Dateien meldet die Ausgabe.

## Lizenz beim Umzug

Die Lizenz einer Schule gilt nur auf einem Server. Nach dem Import ist die Schule am neuen Server zunächst **nicht lizenziert**,
Schüler können sich noch nicht anmelden, solange die Schule am alten Server aktiv ist. Das schützt vor doppelter Nutzung.

1. Schule am alten Server **stilllegen** (siehe [Lebenslauf einer Schule](#lebenslauf-einer-schule)). Stillgelegte Schulen
   melden sich nicht mehr beim Lizenzserver.
2. Die Lizenz mit einem **Transfer-Code** vom alten auf den neuen Server verschieben, siehe [Lizenz-Umzug](../Lizenz-Umzug/index.md)
   (Art **Eine einzelne Schule**). Den Code erzeugen und einlösen Sie auch direkt im Tab **Lizenz** des
   [Cockpits](../Schulkonfiguration/index.md#lizenz-umzug-dieser-schule) der Schule.
3. Ist der alte Server defekt und kann keinen Code mehr erzeugen, weist ein globaler Administrator die Schule direkt am
   Lizenzserver dem neuen Server zu. Das ist in der Lizenzserver-Anwendung beschrieben.

**Entwicklungsrechner:** Wird eine exportierte Schule zur Fehlersuche auf einem Entwicklungsrechner eingespielt, erhält sie
automatisch eine Entwicklerlizenz, ohne Transfer. Der Original-Server bleibt unverändert aktiv.

## Lebenslauf einer Schule

Eine Schule durchläuft drei Stufen, jede ist eine eigene Aktion im Setup-Service:

| Stufe | Wo | Wirkung |
|---|---|---|
| **Stilllegen** | Cockpit der Schule, Tab **Container** (Betrieb) oder Tab **Schulen** der Hauptseite | Alle Container der Schule werden gestoppt und bei Backup und Update nicht mehr gestartet. Die Schule meldet sich nicht mehr beim Lizenzserver. Datenbank und Dateien bleiben vollständig erhalten. **LeTTo-Server aktivieren** macht es rückgängig (der alte LeTTo-Server entfällt später einmal, bitte mit der App arbeiten). |
| **Schule löschen** | Cockpit, Tab **Verwaltung**, Karte **Gefährliche Aktionen** | Nur für stillgelegte Schulen. Die Schule wird aus der Konfiguration entfernt, ihre **Daten bleiben** (Datenbank, Fotos, Projekte, Kennlinien, öffentliche Dateien) und werden als gelöscht vermerkt. |
| **Endgültig löschen** | Menü **Verwaltung → [Gelöschte Schulen](../Geloeschte-Schulen/index.md)** | Entfernt die Daten wirklich und unwiderruflich. Das Kürzel muss zur Bestätigung eingetippt werden. |

**Bilder werden nie gelöscht.** Der Bilderpool `storage/images` wird von allen Schulen gemeinsam genutzt, ein Bild kann in
mehreren Schulen vorkommen. Nicht mehr benötigte Bilder werden später durch eine eigene Bereinigung gefunden.

Empfohlene Reihenfolge nach einem erfolgreichen Umzug: Schule am neuen Server prüfen, Schule am alten Server stilllegen,
später löschen und, wenn die Daten sicher nicht mehr gebraucht werden, endgültig löschen.

## siehe auch

* [Schul-Transfer](../Schul-Transfer/index.md) · [Gelöschte Schulen](../Geloeschte-Schulen/index.md) · [Schulkonfiguration](../Schulkonfiguration/index.md)
* [Lizenz-Umzug](../Lizenz-Umzug/index.md) · [Lizenzvergabe](../../Lizenzvergabe/index.md)
* [Datensicherung](../Datensicherung/index.md) für regelmäßige Sicherungen der Datenbanken

Zurück zur Übersicht: [Setup-Service](../index.md)
