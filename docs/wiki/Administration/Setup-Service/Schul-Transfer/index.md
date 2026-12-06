# Setup-Service: Schul-Transfer

Aufruf: Menü **Verwaltung → Schul-Transfer** auf der [Hauptseite](../Hauptseite/index.md). Die Seite ist nur für den Administrator
des Setup-Service.

Sie dient dazu, [Exportpakete](../Schul-Umzug/index.md) einer Schule auf diesen Server zu bringen und die Pakete zu verwalten.
Jede Übertragung wird mit einer **SHA-256-Prüfsumme** kontrolliert. Ein Paket erscheint erst nach bestandener Prüfung in der Liste.

## Buttons oben

| Button | Wirkung |
|---|---|
| Zurück | in der Kopfzeile: zurück zur Hauptseite |
| Aktualisieren | lädt die Seite neu |

## Transfer-Schlüssel (am neuen Server)

Für den direkten Transfer von einem alten Server erzeugen Sie hier am **neuen** Server einen Schlüssel.

| Element | Bedeutung |
|---|---|
| Gültigkeit in Stunden (1 bis 72) | wie lange der Schlüssel gilt, Vorgabe 24 |
| Schlüssel erzeugen | erzeugt einen Schlüssel `LTK-…`. Er wird **nur einmal** angezeigt und enthält die Adresse dieses Servers; bitte kopieren und am alten Server im Cockpit der Schule eintragen |

Die Liste zeigt Schlüssel-ID, Erzeugungszeit, Ablaufzeit, Status und das damit empfangene Paket.

| Status | Bedeutung |
|---|---|
| gültig | Schlüssel kann verwendet werden |
| verbraucht | eine Übertragung war erfolgreich, der Schlüssel gilt nicht mehr |
| abgelaufen | Gültigkeit überschritten |
| gesperrt | nach zehn Fehlversuchen gesperrt |

**Widerrufen** löscht einen Schlüssel sofort (mit Rückfrage). Gespeichert wird nur ein Hash des Geheimnisses, der Schlüssel
selbst lässt sich nicht erneut anzeigen. Ohne gültigen Schlüssel nimmt der Server keine Pakete über die Transfer-Schnittstelle an.

## Paket im Browser hochladen

| Feld | Bedeutung |
|---|---|
| Exportpaket (.zip) | das Paket, genau so benannt wie beim Export (`<schule>-export-<datum>-<uhrzeit>.zip`) |
| Prüfsummen-Datei (.sha256, optional) | die Datei `.sha256` vom alten Server; ist sie angegeben, wird die Gesamtprüfsumme am Ende verglichen |
| Hochladen | überträgt das Paket in Teilstücken von 8 MB, jedes mit eigener SHA-256-Prüfsumme; ein Fortschrittsbalken zeigt den Stand |

Wird der Upload abgebrochen, setzt ein erneuter Start beim zuletzt empfangenen Teilstück fort. Stimmt eine Prüfsumme nicht
oder ist die Datei kein gültiges Exportpaket, wird sie verworfen und die Seite meldet den Fehler. Ist genau dieses Paket
schon vorhanden, meldet die Seite das, ohne etwas zu übertragen. Der Browser berechnet die Teilstück-Summen mit der
Funktion `crypto.subtle`, die nur über HTTPS oder auf `localhost` verfügbar ist.

## Pakete auf diesem Server

Alle Exportpakete in `/opt/letto/docker/storage/transfer` mit Dateiname, Größe, Zeitpunkt und SHA-256. Pakete ohne gespeicherte
Prüfsumme (zum Beispiel ältere) lassen sich mit **Berechnen** nachträglich prüfen. **Download** lädt das Paket im Browser
herunter, **Löschen** entfernt Paket und Prüfsummen-Datei (mit Rückfrage).

Zum Anlegen einer Schule aus einem Paket: Tab **Schulen** der Hauptseite → **Schule hinzufügen** → **Aus Exportpaket anlegen**.

## siehe auch

* [Schule auf einen anderen Server umziehen](../Schul-Umzug/index.md)
* [Explorer](../Explorer/index.md) für die Dateien in `storage/transfer`

Zurück zur Übersicht: [Setup-Service](../index.md)
