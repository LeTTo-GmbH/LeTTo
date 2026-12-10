# Setup-Service: Service-Konfiguration (Cockpit eines Services)

Aufruf: Button **Konfiguration** bei einem Service oder Container im Tab [Services](../Services/index.md) der Hauptseite.

Die Konfigurationsseite bündelt alles, was einen einzelnen Container betrifft, auf einer Seite mit Tabs – für die Services
(`login`, `edit`, `question`, `main`, `export`, die Plugins, `download`, `app`, `htmlpreview` …) und genauso für **MySQL**,
**MongoDB**, **Redis**, den **Setup-Service** selbst und den **Proxy**. Sie arbeitet wie die [Schulkonfiguration](../Schulkonfiguration/index.md).
Die gemeinsamen Seiten ([Update-Konfiguration](../Update-Konfiguration/index.md), [Datenbanken](../Datenbanken/index.md),
[Proxy-Konfiguration](../Proxy-Konfiguration/index.md), [Docker-Status](../Docker-Status/index.md)) bleiben bestehen und
werden dadurch nicht ersetzt.

Die Kopfzeile zeigt Name und Container des Services, die **Ampel**, den Zustand (läuft/gestoppt), die Revision und den Tag
(Update-Plan). Ist die Ampel nicht grün, steht darunter in einer Warnung, warum.

![Tab Übersicht der Service-Konfiguration](uebersicht.png)

## Die Ampel

In der Service-Liste und in der Kopfzeile zeigt ein farbiger Punkt den Zustand des Services. Der Tooltip nennt die Gründe.

| Farbe | Bedeutung |
|---|---|
| grün | alles in Ordnung |
| gelb | Text **Update**, wenn nur ein Update verfügbar ist; bei einem anderen oder mehreren Gründen **Probleme** (alle Gründe stehen im Tooltip): Update verfügbar, Revision unbekannt, CPU-Last über 90 %, Speicher über 90 % (bei MySQL, Mongo und Redis zählt der Speicher nicht, sie nutzen ihren Puffer immer aus), Container startet gerade oder nur ein Teil der Container einer Compose-Datei ist gesund |
| rot | schwerwiegend oder nicht funktionsfähig: Container fehlt, läuft nicht oder ist nicht gesund (`unhealthy`) |

Zusätzlich zeigt die Service-Liste seit wann der Container läuft (z. B. `14 h`), die **CPU-** und **Speicherauslastung als
Balken** (bis 70 % grün, ab 70 % gelb, ab 90 % rot) und das Abzeichen des Update-Plans (`daily`, `beta`, `stable` oder der
verwendete Tag, bei den Datenbanken die Serie).

## Tabs

| Tab | Inhalt |
|---|---|
| Übersicht | Service, Container, Image, Compose-Pfad und -Datei, Docker-Status, der Pfad hinter dem Proxy, **Swagger** und die **Dokumentation** des Services |
| Container | **Betrieb** (RESTART/START, STOP, UPDATE) und die **Konfigurationsdateien**, siehe unten |
| Einstellungen | **Speicherbedarf** und alle `.env`-Variablen des Services, siehe unten |
| Logfiles | das Protokoll des Containers (`docker logs`) |
| Last &amp; Statistik | aktuelle Werte (CPU, Speicher, Netzwerk, Prozesse) und der Verlauf von CPU und Speicher über 24 Stunden, 7 oder 30 Tage |
| Datenbank | nur bei MySQL, Mongo und Redis: Zustand der Datenbank und Link zur Seite [Datenbanken](../Datenbanken/index.md) für Backups und Wiederherstellung |
| Update | Revision des Containers und die verfügbaren Revisionen (BETA, DAILY, STABLE, LATEST), **UPDATE**, der Update-Plan (**beta**, **daily**, **stable** oder ein eigener Tag), **Service löschen** |

In der Kopfzeile führt **Zurück** zur Hauptseite, **Aktualisieren** lädt die Seite neu.

![Tab Container: Betrieb, Proxy-Konfiguration und Compose-Datei](container.png)

## Container: Betrieb und Konfigurationsdateien

| Button | Wirkung |
|---|---|
| RESTART / START | startet den Container neu (`down`/`up`); START erscheint, wenn er nicht läuft |
| STOP | stoppt den Container nach einer Rückfrage – bei MySQL, Mongo, Redis oder Proxy fallen damit alle Schulen aus. Beim Setup-Service gibt es keinen STOP, weil er sich nicht selbst stoppen kann |
| UPDATE | lädt das Image mit dem Tag aus der Compose-Datei und startet den Container neu |
| EDIT YAML | öffnet die Compose-Datei des Containers im [Datei-Editor](../Datei-Editor/index.md) |
| UPDATE YAML | ersetzt die Compose-Datei durch die aktuelle Vorlage aus dem Setup; **eigene Änderungen in der Datei gehen verloren** |
| EDIT Proxy conf | öffnet die **Proxy-Konfiguration** des Services (`<service>.conf`, beim Setup `config.conf`) im Editor |
| Proxy neu laden | prüft nginx und lädt die Konfiguration neu, damit Änderungen wirken |
| Proxy Konfiguration | nur beim Proxy: öffnet die gemeinsame Seite [Proxy-Konfiguration](../Proxy-Konfiguration/index.md) |

Unter den Buttons stehen links die Proxy-Konfiguration (`.conf`) und rechts die Compose-Datei (`.yml`) des Services. Bearbeitet
wird nur über die Buttons. Der Proxy-Eintrag kann bei Updates vom Setup neu geschrieben werden, eigene Änderungen gehen dann
verloren. Bei MySQL, Mongo, Redis und Proxy gibt es keine eigene `.conf`, dort steht nur die Compose-Datei.

![Tab Einstellungen: Speicherbedarf und Variablen](einstellungen.png)

## Einstellungen: Speicher und Variablen

Der Tab liest die Compose-Datei des Services und zeigt, welche `.env`-Variablen sie verwendet.

### Speicherbedarf

| Feld | Bedeutung |
|---|---|
| Aktuell belegt | Speicher, den der Container jetzt verwendet, und sein Limit. Ab 90 % erscheint eine Warnung, dass der Speicher knapp ist |
| Speicherlimit des Containers | Obergrenze für den ganzen Container, z. B. `1G` oder `1500M` (Variable `<SERVICE>_MEMORY_LIMIT`, beim Setup `MEMORY_LIMIT`) |
| Java-Heap maximal (`-Xmx`) | Obergrenze für den Java-Speicher des Services (Variable `JAVA_OPTS_<SERVICE>`) |
| Java-Heap beim Start (`-Xms`) | Anfangsgröße des Java-Speichers |

Unter jedem Feld steht der Standard der Vorlage; ein leeres Feld verwendet ihn. Der Heap ist nur ein Teil des Containers
(Metaspace, Threads und andere Bereiche kommen dazu): `-Xmx` sollte höchstens etwa **70 bis 80 % des Limits** sein, bei mehr
warnt das Setup. Ungültige Eingaben (z. B. `abc`) und ein Start-Heap über dem maximalen Heap werden abgelehnt. Bei den
Datenbank-Containern (MySQL, Mongo, Redis, Proxy) gibt es nur das Limit.

Hinweis zu MySQL: ohne eigene Variable `MYSQL_MEMORY_LIMIT` gilt die allgemeine `MEMORY_LIMIT` aus der `.env`. Soll MySQL mehr
Speicher bekommen als das Setup, sollte `MYSQL_MEMORY_LIMIT` gesetzt werden.

### Variablen der `.env`

Die Tabelle listet alle weiteren Variablen der Compose-Datei mit Wert, Standard (grau) und Beschreibung. Ein leeres Feld
verwendet den Standard. Geschrieben werden nur geänderte Werte, Passwörter und Schlüssel werden verdeckt angezeigt. Die
Variablen stehen in der gemeinsamen `.env`, die sich auch als Tabelle bearbeiten lässt ([.env als Tabelle](../Env-Tabelle/index.md)).

| Button | Wirkung |
|---|---|
| Speichern | schreibt die Werte in die `.env` (die bisherige Datei wird vorher gesichert), der Container läuft unverändert weiter |
| Speichern und neu starten | speichert und startet den Container neu (mit Rückfrage), damit die Werte wirken |

![Tab Last und Statistik](last.png)

![Tab Update](update.png)

## Besonderheiten

* **Setup Docker:** RESTART und UPDATE starten das Setup über einen Hilfscontainer selbst neu. Die Sitzung geht dabei verloren,
  nach etwa 20 Sekunden die Seite neu laden und neu anmelden.
* **MySQL, Mongo, Redis:** Das Update der Datenbank-Container erfolgt über die Seite [Datenbanken](../Datenbanken/index.md)
  (Backup, gleiche Hauptversion, Rückfall). Der Tag ist hier die Serie der Datenbank.
* Änderungen in der `.env` oder in einer Compose-Datei wirken erst nach einem Neustart des Containers.

## siehe auch

* [Tab Services](../Services/index.md) – die Liste aller Container mit Ampel
* [Schulkonfiguration](../Schulkonfiguration/index.md) – dasselbe Cockpit für eine Schule
* [Update-Konfiguration](../Update-Konfiguration/index.md) – Updates aller Services auf einer Seite
* [.env als Tabelle](../Env-Tabelle/index.md)

Zurück zur Übersicht: [Setup-Service](../index.md)
