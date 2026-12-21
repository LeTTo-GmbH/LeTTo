# Setup-Service: Schulkonfiguration (Cockpit einer Schule)

Aufruf: Button **Konfiguration** bei einer Schule im Tab [Schulen](../Schulen/index.md) der Hauptseite.

Das Cockpit bündelt alles, was eine einzelne Schule am Server betrifft, auf einer Seite mit Tabs. Die Kopfzeile zeigt Kürzel
und Namen der Schule, den Betrieb, den Zustand von LeTTo-Server und Data-Service, die Datenbank, die Zahl der Schüler und das
Ablaufdatum der Lizenz.

| Tab | Inhalt |
|---|---|
| Übersicht | Kürzel, Schulname, Betrieb und letzte Sicherung der Schule |
| Container | **Betrieb** (LeTTo-Server aktivieren, ohne Server betreiben, **stilllegen**) und die **Konfigurationsdateien**: die Compose-Datei des LeTTo-Servers (nur bei aktivem Server), die des eigenen Data-Service (nur bei eigenem, laufendem Data-Service), die **Proxy-Konfiguration** `letto<schule>.conf` der Schule (wird unter den Buttons angezeigt, bearbeiten im Datei-Editor) und **Proxy neu laden** (prüft nginx und lädt neu, damit Änderungen wirken). Der Proxy-Eintrag wird beim Umschalten des Betriebs und bei Updates vom Setup neu geschrieben, eigene Änderungen gehen dann verloren |
| Einstellungen | Werte der Schule aus der `.env` (zum Beispiel Speicher und Java-Optionen); ein leeres Feld entfernt den Wert, dann gilt der Standard der Vorlage; Änderungen wirken nach dem Neustart der Schule |
| Benutzer | Benutzer der Schule suchen, neu anlegen und die aktuell angemeldeten Benutzer ansehen; Karte **Passwort vergessen: ausgeschlossene Rollen** (Rollen dieser Schule ohne Link, zusätzlich zur Server-Vorgabe, siehe [Passwort vergessen](../../../Konfiguration/Passwort-vergessen/index.md#einschränkung-je-rolle)) und darin **Kennwortrichtlinie der Schule** (Mindestlängen, Änderung unsicherer Passwörter erzwingen, siehe [Passwortregeln](../../../Konfiguration/Passwort-Richtlinie/index.md#einstellungen)); Karten **Zweiter Faktor: Pflicht je Rolle** und **Anmeldearten je Rolle** (erlaubte Anbieter, Passwort und Faktorarten, siehe [Anmeldearten je Rolle](../Keycloak/Anmeldearten/index.md)); im Dialog **2FA** eines Benutzers auch Fehlversuche und **Wartezeit aufheben** |
| Logfiles | **Protokolle** der Container (out und err nur bei aktivem LeTTo-Server, LOG-Data des Data-Service), Logdateien der Schule ansehen, darin suchen und bereinigen |
| Last &amp; Statistik | aktuelle Werte der Container, Verlauf und Kennzahlen im Zeitraum, Benutzeraktivität |
| Datenbank | Zustand der Datenbank und des letzten Dumps; Dump erzeugen und herunterladen; Datenbank neu erstellen (alle Daten gehen verloren); **Reparatur der Datenbank** (nur wenn nötig: Benutzer, Datenbank, Passwort, Patch auf 6500, Restkey und Lizenz abgleichen) |
| Lizenz | Gültigkeit, Schüler- und Lehreranzahl; Lizenz prüfen, Verlauf ansehen und neu berechnen; **Lizenz-Umzug dieser Schule** (Transfer-Code erzeugen und einlösen) |
| Verwaltung | Schuldaten bearbeiten, **Domain** der Schule, **Export für den Serverumzug** und **Gefährliche Aktionen** (Schule löschen) |

In der Kopfzeile führt **Zurück** zur Hauptseite, **Aktualisieren** lädt die Seite neu.

## Betrieb: aktiv, ohne Server, stillgelegt

Im Tab **Container** wird der Betrieb der Schule umgeschaltet (jeweils mit Rückfrage):

| Betrieb | Wirkung |
|---|---|
| aktiv | alle Container der Schule laufen |
| ohne Server | der alte LeTTo-Server der Schule wird gestoppt, `/letto<schule>` leitet in die App um |
| **stillgelegt** | alle Container der Schule werden gestoppt und bei Backup und Update nicht mehr gestartet. Die Schule meldet sich nicht mehr beim Lizenzserver. Datenbank und Dateien bleiben erhalten. **LeTTo-Server aktivieren** macht es rückgängig (der alte LeTTo-Server entfällt später einmal, bitte mit der App arbeiten) |

Stilllegen ist die Voraussetzung zum Löschen der Schule, siehe [Lebenslauf einer Schule](../Schul-Umzug/index.md#lebenslauf-einer-schule).

## Lizenz-Umzug dieser Schule

Im Tab **Lizenz** liegt die Karte **Lizenz-Umzug dieser Schule**. Sie verschiebt die Lizenz nur dieser Schule auf einen anderen
Server; der Umzug des ganzen Servers steht unter [Lizenz-Umzug](../Lizenz-Umzug/index.md).

| Element | Wirkung |
|---|---|
| Gültigkeit in Stunden (1 bis 72) | wie lange der Code gilt, Vorgabe 24 |
| Code erzeugen | erzeugt am alten Server einen Transfer-Code `LTC-…` für genau diese Schule. Er erscheint nur jetzt, gilt einmal und läuft ab |
| Transfer-Code einlösen | am neuen Server: den Code vom alten Server eingeben und einlösen (mit Rückfrage). Danach ist die Schule dort lizenziert und am alten Server vom Lizenzserver abgewiesen |

Voraussetzung ist, dass der Server am Lizenzserver angemeldet ist. Der Ablauf mit Export und Import steht unter
[Schule auf einen anderen Server umziehen](../Schul-Umzug/index.md#lizenz-beim-umzug).

## Verwaltung

### Export für den Serverumzug

Erzeugt ein Paket mit allen Daten der Schule, listet die vorhandenen Pakete mit Prüfsumme und überträgt sie zu einem anderen
Server. Ablauf und Inhalt: [Schule auf einen anderen Server umziehen](../Schul-Umzug/index.md).

### Gefährliche Aktionen

| Button | Wirkung |
|---|---|
| lösche Schule | nur für **stillgelegte** Schulen, mit Rückfrage. Entfernt die Schule aus der Konfiguration (`.env` wird vorher gesichert). Datenbank, Schülerfotos, Projekte, Kennlinien und öffentliche Dateien **bleiben erhalten** und stehen danach unter [Gelöschte Schulen](../Geloeschte-Schulen/index.md); dort werden sie endgültig gelöscht |

Ist die Schule nicht stillgelegt, ist der Button gesperrt und ein Hinweis erklärt, dass sie zuerst im Tab **Container** stillgelegt
werden muss.

## siehe auch

* [Schule anlegen und bearbeiten](../Schule-bearbeiten/index.md) (Schuldaten, Administratoren)
* [Schule auf einen anderen Server umziehen](../Schul-Umzug/index.md) · [Schul-Transfer](../Schul-Transfer/index.md) · [Gelöschte Schulen](../Geloeschte-Schulen/index.md)

Zurück zur Übersicht: [Setup-Service](../index.md)

## Falsch laufende Container

Läuft ein Container, der laut Betrieb (ohne Server, stillgelegt) nicht laufen soll, erscheint oben in der Schulkonfiguration eine Warnung mit dem Button **Falsch laufende Container stoppen**. Er stoppt den Container und setzt seine Neustart-Richtlinie auf `no`, damit er nach einem Neustart von Docker oder Server nicht von selbst wieder startet (die Compose-Dateien verwenden `restart: always`). Beim Umschalten des Betriebs setzt das Setup die Richtlinie ebenfalls (`no` beim Stoppen, `always` beim Starten).
