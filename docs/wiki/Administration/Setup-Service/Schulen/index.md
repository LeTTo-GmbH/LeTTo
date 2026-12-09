# Setup-Service: Tab Schulen

![Tab Schulen der Hauptseite](schulen.png)

Der Tab **Schulen** der [Hauptseite](../Hauptseite/index.md) zeigt in der Karte **Installierte Schulen am Server** alle
Schulen dieses Servers. Die Zahl im Tab ist die Anzahl der Schulen. Jede Schule besteht aus zwei Containern:
dem LeTTo-Server `letto-server-<schule>` und dem Data-Service `letto-data-<schule>`.

## Anzeige je Schule

| Element | Bedeutung |
|---|---|
| Schulname | Bezeichnung der Schule, Link auf die Login-Seite der Schule in der App (`https://<server>/app/pages/login/<schule>`, mit [eigener Domain](../../Schul-Domain/index.md) über diese) |
| Kürzel | Kurzbezeichnung der Schule, ebenfalls ein Link; daneben als Abzeichen die eigene Domain der Schule, wenn eine eingerichtet ist |
| S / D | **S** = LeTTo-Server, **D** = eigener Data-Service der Schule. Grün = läuft, rot = sollte laufen, läuft aber nicht, orange = läuft, obwohl er laut Betrieb nicht laufen soll. Ein Buchstabe erscheint nur, wenn der Container laufen soll: bei „ohne Server“ und gemeinsamem Data-Service fehlen beide, es steht nur **OK**. Orange S: im Cockpit stoppen („Falsch laufende Container stoppen“) |
| LIC | Lizenzstatus; z. B. `LICrestkey noLIC`, wenn Restkey oder Lizenz fehlen |
| v2 | neue [Lizenzvergabe](../../Lizenzvergabe/index.md): grün = Token gültig, orange = Pflichtcheck versäumt, rot = gesperrt, abgelaufen oder ungültig; der Tooltip nennt Einzelheiten |
| Datum (x/y) | Ablaufdatum der Lizenz – grün, orange (läuft in weniger als 20 Tagen ab) oder rot (abgelaufen) – und daneben ein Balken mit den vergebenen/erlaubten Schülerlizenzen (grün, orange ab 90 %, rot bei Limit) samt Lehrerzahl; **Keine Lizenz**, wenn die Schule keinen Lizenzcode hat |
| Letto … / Data … | Revision sowie CPU- und Speicherauslastung der **laufenden** Container in einer Zeile; gestoppte Container erscheinen nicht; rot = nicht die aktuelle Revision (in Klammern die verfügbare) |

## Button und Abzeichen je Schule

Je Schule gibt es nur den Button **Konfiguration**. Er öffnet die [Schulkonfiguration](../Schulkonfiguration/index.md) (Cockpit der Schule), in der
alle Aktionen der Schule liegen. Daneben stehen Abzeichen mit Angaben zum Aufbau der Schule:

| Abzeichen | Bedeutung |
|---|---|
| LeTTo-Server | die Schule betreibt den alten LeTTo-Server (Betrieb aktiv). Bei **ohne Server** und **stillgelegt** steht stattdessen ein Abzeichen mit dem Betrieb vor dem Schulnamen. Der LeTTo-Server entfällt in einer späteren Version |
| Data-Service gemeinsam / Eigener Data-Service | die Schule nutzt den gemeinsamen Data-Service aller Schulen oder hat einen eigenen Container `letto-data-<schule>` |

Wo die früheren Buttons der Liste jetzt zu finden sind:

| Früherer Button | Jetzt im Cockpit |
|---|---|
| out, err, LOG-Data | Tab Logfiles, Karte Protokolle (out und err nur bei aktivem LeTTo-Server, LOG-Data nur wenn der Data-Service der Schule bedient wird) |
| EDIT LeTTo-Server YAML, EDIT Schul-Dataservice YAML, UPDATE YAML | Tab Container, Karte Konfiguration (yml) |
| RESTART, STOP, UPDATE, LeTTo-Server aktivieren / deaktivieren, Stilllegen | Tab Container, Karte Betrieb |
| Domain | Tab Verwaltung (richtet eine [eigene Domain](../../Schul-Domain/index.md) ein bzw. entfernt sie) |
| edit Daten | Tab Verwaltung ([Schule bearbeiten](../Schule-bearbeiten/index.md)) |
| LICENSE, LIZENZEN NEU BERECHNEN, LIZENZHISTORIE | Tab Lizenz |
| Download des SQL-Dump, erzeuge SQL-Dump | Tab Datenbank |
| Benutzer anlegen, Datenbank anlegen, Passwort setzen, Datenbank auf 6500 patchen, Restkey und Lizenz zwischen `.env` und Schul-Datenbank abgleichen | Tab Datenbank, Karte Reparatur der Datenbank. Sie erscheint nur, wenn eine dieser Aktionen gerade gebraucht wird |

## Schule hinzufügen

Der Button **Schule hinzufügen** oben rechts öffnet [Schule bearbeiten](../Schule-bearbeiten/index.md) im Modus
„Neue Schule“. Ohne Schulen steht hier „Auf diesem Server sind noch keine Schulen installiert.“

## siehe auch

* [Schule auf einen anderen Server umziehen](../Schul-Umzug/index.md), [Gelöschte Schulen](../Geloeschte-Schulen/index.md)
* Sicherung und Wiederherstellung der Schul-Datenbanken: [Datenbanken](../Datenbanken/index.md), [Datensicherung](../Datensicherung/index.md)
* [Tab Services](../Services/index.md) · [Tab Question-Services](../Question-Services/index.md)

Zurück zur Übersicht: [Setup-Service](../index.md)
