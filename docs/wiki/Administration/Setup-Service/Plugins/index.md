# Setup-Service: Plugins

![Plugins](plugins.png)

Aufruf: Menü **Konfiguration → Plugins** auf der [Hauptseite](../Hauptseite/index.md).

Plugins sind eigene Docker-Container (z. B. Uhr, LeTTo-Plugins, Sourcecode-Plugin), die zusätzliche Fragetypen und
Grafiken liefern. Jedes Plugin meldet sich beim Start selbst beim Setup-Service an. Diese Seite zeigt alle
angemeldeten Plugin-Services; die Angaben zu den Plugins werden dabei direkt beim jeweiligen Container abgefragt.
Plugins werden entweder aus dem [Plugin-Katalog](../Plugin-Katalog/index.md) installiert oder von Hand angelegt.
Mehr zu Plugins: [Plugins](../../../Plugins/index.md).

## Buttons

| Button | Wirkung |
|---|---|
| Zurück | in der Kopfzeile: zurück zur Hauptseite |
| Aktualisieren | in der Kopfzeile: Angaben der Plugins neu abfragen |
| Plugin-Katalog | in der Kopfzeile: Plugins aus dem geprüften Katalog von plugin.letto.at installieren – siehe [Plugin-Katalog](../Plugin-Katalog/index.md) |
| hinzufügen | in der Kopfzeile: neues Plugin anlegen – siehe [Plugin hinzufügen](../Plugin-hinzufuegen/index.md) |

## Registrierte Plugin-Services

| Spalte | Bedeutung |
|---|---|
| Name | Name des Plugin-Service |
| Dockername | Name des Containers |
| Aktion | **bearbeiten** öffnet die Details (siehe unten) |
| Registrierung | Zeitpunkt der letzten Anmeldung beim Setup |
| Start | Startzeit des Containers |
| URI extern | Adresse des Plugins von außen (über den Proxy) |
| URI intern | Adresse im Docker-Netzwerk `nw-letto` |
| NW-Letto | Hostname im Docker-Netzwerk |
| Version | Version des Plugin-Service |
| Plugins | Plugin-Typen, die dieser Service liefert |
| IP | IP-Adresse des Containers |

Ein Plugin-Container wird wie jeder andere Service im Tab [Services](../Services/index.md) gestartet, gestoppt und
aktualisiert.

## Plugin-Details

![Plugin-Details](plugin-details.png)

**bearbeiten** zeigt alle Angaben eines Plugin-Service und bietet die Aktionen für seinen Container.

| Button | Wirkung |
|---|---|
| Zurück | in der Kopfzeile: zurück zur Liste |
| Dateien bearbeiten | öffnet `/opt/letto/docker/proxy/<name>.conf` und `docker-service-<name>.yml` gemeinsam in der Seite [Plugin hinzufügen](../Plugin-hinzufuegen/index.md); vor dem Speichern werden beide geprüft |
| Starten | startet den Container (`docker compose up -d`) |
| Neu starten | startet den Container neu |
| Image aktualisieren | lädt das Image neu (bis zu 3 Versuche) und startet den Container damit; kann das Image nicht geholt werden, bleibt der Container unverändert und die Befehlsausgabe meldet es |
| Logs | zeigt die letzten 1000 Zeilen des Container-Logs in der [Befehlsausgabe](../Befehlsausgabe/index.md) |
| Proxy prüfen und neu starten | startet den Proxy abgesichert neu (mit Rückfrage – alle Schulen sind dabei kurz nicht erreichbar): fehlerhafte Proxy-Dateien werden deaktiviert, und es wird gewartet, bis der Proxy wieder funktioniert – siehe [Proxy-Konfiguration](../Proxy-Konfiguration/index.md#fehlerhafte-konfigurationsdateien) |

Hat sich ein Plugin noch nicht beim Setup angemeldet (z. B. gleich nach dem Anlegen), zeigt die Seite statt der Angaben
einen Hinweis; die Buttons stehen trotzdem zur Verfügung.

| Karte | Inhalt |
|---|---|
| Plugin : &lt;dockername&gt; | Name, Dockername, Registrierung, Start, URI extern/intern, NW-Letto, Benutzername und Passwort für die Verbindung zum Plugin, Version, Autor, Betriebssystem, Zeichenkodierung, IP, Lizenz, Programmiersprache, Parameter |
| Plugins | je Plugin-Typ: Version, WikiHelp und Help-URL, Standard-Konfiguration, Math, Plugin-Typ (Java-Klasse), Init-JS, JavaScript, Input-Element, Cacheable und die unterstützten Variablen-Arten |
| JavaScript-Bibliotheken | JavaScript-Dateien, die das Plugin im Browser lädt |

Das Passwort der Plugin-Verbindung ist verdeckt und wird mit dem Auge-Symbol sichtbar.

Zurück zur Übersicht: [Setup-Service](../index.md)
