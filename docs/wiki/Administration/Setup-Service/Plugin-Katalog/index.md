# Setup-Service: Plugin-Katalog

Aufruf: Seite [Plugins](../Plugins/index.md) (Menü **Konfiguration → Plugins**), Button **Plugin-Katalog** in der Kopfzeile.

Der Plugin-Katalog ist die Liste der Plugins, die das LeTTo-Team auf [plugin.letto.at](https://plugin.letto.at/) geprüft, freigegeben und signiert hat. Ein Plugin aus dem Katalog wird mit einem Klick installiert: Das Setup-Service schreibt die Proxy- und die Compose-Datei, holt das Image und startet den Container. Dateien von Hand zu kopieren (siehe [Plugin hinzufügen](../Plugin-hinzufuegen/index.md)) ist dafür nicht nötig.

Wie Entwickler Plugins veröffentlichen, steht unter [Plugin entwickeln und veröffentlichen](../../../Plugins/plugin-entwickeln/index.md).

## Warum Plugins aus dem Katalog sicher sind

Ein Plugin ist fremder Code, der auf dem Server mit den Daten der Schule läuft. Deshalb prüft das Setup-Service jedes Paket **vor** dem Schreiben selbst, unabhängig von der Prüfung am Plugin-Server:

* Die **Ed25519-Signatur** des Plugin-Servers muss zu einem der im Setup-Service eingebauten Schlüssel passen. Ein veränderter oder fremder Inhalt wird abgelehnt.
* Die **Regeln** für Compose- und Proxy-Datei müssen eingehalten sein: genau ein Dienst, Speicherlimit, Image mit festem Digest, nur das Netz `nw-letto`, keine erhöhten Rechte (`privileged` u. ä.), kein `docker.sock`, Ports nur an `127.0.0.1`, nur eigene Log-/Bild-/Plugin-Verzeichnisse und benannte Volumes, und nur die erlaubten Variablen. Passwörter und Schlüssel des Servers (Datenbanken, `JWT_SECRET`, `SERVER_SECRET`) erhält ein Katalog-Plugin nie. Die Regeln stehen unter [Sicherheitsregeln](../../../Plugins/plugin-entwickeln/sicherheitsregeln/index.md).
* Danach laufen die gleichen Tests wie beim Anlegen von Hand: Test der Proxy-Datei mit nginx und Prüfung der Compose-Datei.

Besteht ein Paket eine Prüfung nicht, wird **nichts** geschrieben. Die Seite nennt dann die verletzten Regeln.

## Liste

Die Seite zeigt alle Plugins des Katalogs, jeweils in der aktuellen freigegebenen Version.

| Spalte | Bedeutung |
|---|---|
| Name | Name des Plugins (in der Sprache der Oberfläche) und darunter die Kennung |
| Beschreibung | Kurzbeschreibung des Entwicklers |
| Entwickler | Entwickler des Plugins |
| Version | aktuelle Version im Katalog |
| Installiert | auf diesem Server installierte Version, sonst leer |
| Status | siehe unten; dazu ggf. der Hinweis „Dateien vom Admin geändert“ |
| Aktion | **Installieren** bzw. **Aktualisieren** bzw. **Details**, **Entfernen** und **Vorherige Version** |

| Status | Bedeutung |
|---|---|
| nicht installiert | das Plugin ist im Katalog, aber nicht auf diesem Server |
| installiert | die installierte Version ist die aktuelle |
| Update verfügbar | der Katalog hat eine neuere Version |
| zurückgezogen – bitte entfernen | das LeTTo-Team hat die Version zurückgezogen (zB. wegen eines Sicherheitsproblems); sie kann nicht mehr installiert werden. Ein installiertes Plugin läuft weiter, sollte aber entfernt werden. Auch ein Plugin, das der Katalog gar nicht mehr kennt, erscheint so. |
| von Hand angelegt | auf dem Server gibt es schon ein Plugin mit dieser Kennung, das nicht aus dem Katalog stammt. Es wird nie überschrieben. |

Kopfzeile: **Zurück** (zur Seite [Plugins](../Plugins/index.md)) und **Aktualisieren** (Liste neu vom Plugin-Server holen).

### Plugin-Server nicht erreichbar

Ist der Plugin-Server nicht erreichbar (kein Internet, Wartung, Ausfall), zeigt die Seite einen gelben Hinweis mit der Ursache und darunter die Liste der **bereits über den Katalog installierten Plugins** mit ihrer Version. Das Setup-Service und alle installierten Plugins laufen unverändert weiter; nur Installieren und Aktualisieren sind bis zur nächsten Erreichbarkeit nicht möglich.

## Plugin installieren

1. In der Liste bei einem Plugin **Installieren** (oder **Aktualisieren**) wählen. Es öffnet sich die Detailseite.
2. Die Detailseite zeigt Beschreibung, Version, Entwickler, Lizenz, das **Image** mit Digest, Links auf Dokumentation und Quellcode, den Status und das Ergebnis der Prüfung („Signatur und Regeln bestanden“ bzw. die Liste der Verstöße).
3. Die Karte **Diese Dateien werden geschrieben** nennt `docker-service-<id>.yml` und `<id>.conf`. Die Karte **Rechte und Verzeichnisse des Plugins** listet, was der Container bekommt (zB. eingebundene Verzeichnisse und Ports). Das ist die Grundlage, um zu entscheiden, ob man dem Plugin vertraut.
4. **Installieren** in der Kopfzeile (nur sichtbar, wenn die Prüfung bestanden ist) fragt nach und führt dann aus: Dateien schreiben, Image holen, Container starten. Der Verlauf steht in der [Befehlsausgabe](../Befehlsausgabe/index.md). Danach öffnet sich die Seite des Plugins ([Plugins](../Plugins/index.md), Details).
5. Das Plugin meldet sich beim Start selbst beim Setup-Service an und erscheint dann in der Liste der registrierten Plugin-Services. Damit der Proxy den neuen Pfad kennt, wird er dabei abgesichert neu gestartet, siehe [Proxy-Konfiguration](../Proxy-Konfiguration/index.md).

Das Setup-Service merkt sich je Katalog-Plugin die installierte Version, den Digest des Images und die Prüfsummen der geschriebenen Dateien (Verzeichnis `plugin-katalog` neben den Compose-Dateien).

## Aktualisieren

Hat der Katalog eine neuere Version, steht in der Liste „Update verfügbar“ und der Button heißt **Aktualisieren**. Der Ablauf ist derselbe wie bei der Installation. Die Dateien der bisherigen Version bleiben als **vorherige Version** erhalten.

Updates werden nie automatisch eingespielt: Ein Administrator entscheidet, wann und ob er aktualisiert.

## Vom Administrator geänderte Dateien

Hat ein Administrator die Proxy- oder Compose-Datei eines Katalog-Plugins nach der Installation von Hand geändert (zB. andere Ports), erkennt das Setup-Service das an den Prüfsummen. Die Liste zeigt dann „Dateien vom Admin geändert“.

* Beim **Aktualisieren** wird nicht stillschweigend überschrieben: Die Rückfrage warnt, dass die Änderungen verloren gehen. Erst nach Bestätigung werden die Dateien ersetzt. Die alte Fassung bleibt als vorherige Version erhalten.
* Beim **Entfernen** gilt dasselbe.
* Ein Plugin, das nicht über den Katalog installiert wurde („von Hand angelegt“), wird vom Katalog nie angefasst.

## Vorherige Version

**Vorherige Version** stellt die Dateien (Proxy- und Compose-Datei) wieder her, die vor der letzten Aktualisierung galten, zB. wenn die neue Version nicht startet. Danach müssen der Container und anschließend der Proxy neu gestartet werden (Seite des Plugins). Die Rückfrage nennt das.

Gibt es keine vorherige Version, meldet die Seite das.

## Plugin entfernen

**Entfernen** stoppt und löscht den Container und löscht die Proxy- und die Compose-Datei des Plugins. Es gibt eine Rückfrage. Danach wird der Proxy abgesichert neu gestartet. Daten des Plugins in eingebundenen Verzeichnissen bleiben am Server erhalten, sofern das Plugin welche hat.

Wird ein Katalog-Plugin auf der Seite des Plugins ([Plugins](../Plugins/index.md), **Plugin entfernen**) entfernt, vergisst der Katalog es ebenfalls; es erscheint wieder als „nicht installiert“.

## Zurückgezogene Plugins

Zieht das LeTTo-Team eine Version zurück, zeigt die Liste „zurückgezogen – bitte entfernen“. Die Version kann nicht mehr installiert werden. Läuft sie auf dem Server, sollte sie entfernt werden, bis der Entwickler eine korrigierte Version veröffentlicht hat. Wie der Rückruf auf Entwicklerseite abläuft, steht unter [Veröffentlichen](../../../Plugins/plugin-entwickeln/veroeffentlichen/index.md).

## Einstellungen des Setup-Service

Normalerweise ist nichts einzustellen. Der Katalog wird von `https://plugin.letto.at/pluginserver/api/v1` geholt. Zwei Eigenschaften des Setup-Service (Spring-Eigenschaften, zB. als Umgebungsvariable `SETUP_PLUGIN_CATALOG_URL` des Containers) ändern das:

| Eigenschaft | Bedeutung |
|---|---|
| `setup.plugin-catalog.url` | Adresse des Katalogs. Neben `https://…` ist auch ein Verzeichnis mit denselben Dateien möglich (für Tests). Leer: kein Katalog. |
| `setup.plugin-catalog.trusted-keys` | zusätzliche öffentliche Schlüssel (Base64, durch Komma getrennt), denen das Setup-Service neben den eingebauten Schlüsseln des Plugin-Servers vertraut |

Die eingebauten Schlüssel stammen vom Plugin-Server des LeTTo-Teams; bei einem Schlüsselwechsel werden sie mit einem Update des Setup-Service ergänzt.

## Siehe auch

* [Plugins im Setup-Service](../Plugins/index.md): registrierte Plugins, Details, Starten und Aktualisieren
* [Plugin hinzufügen](../Plugin-hinzufuegen/index.md): Plugin von Hand aus einer Proxy- und einer Compose-Datei anlegen
* [Plugin entwickeln und veröffentlichen](../../../Plugins/plugin-entwickeln/index.md)

Zurück zur Übersicht: [Setup-Service](../index.md)
