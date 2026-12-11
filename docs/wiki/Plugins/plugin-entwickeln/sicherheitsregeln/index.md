# Sicherheitsregeln

Ein Plugin aus dem Katalog läuft auf dem Server einer Schule neben den Daten von Schülern und Lehrern. Deshalb ist alles, was ein Plugin bekommt, eng begrenzt und wird mehrfach geprüft.

## Was ein Plugin nicht bekommt

* **Keine Passwörter und Schlüssel des Servers:** Zugangsdaten der Datenbanken (MySQL, MongoDB, Redis), `JWT_SECRET`, `SERVER_SECRET`, Docker- und Admin-Zugänge werden nie an ein Plugin aus dem Katalog weitergegeben. Es erhält nur die in [Plugin-Paket](../plugin-paket/index.md) aufgelisteten Variablen.
* **Keine erhöhten Rechte im Container:** `privileged`, zusätzliche Capabilities, Geräte, gemeinsame Prozess- oder Netz-Namensräume sind verboten.
* **Kein Zugriff auf den Docker-Daemon und den Host:** kein `docker.sock`, keine Host-Pfade. Erlaubt sind nur das eigene Log-Verzeichnis, die Verzeichnisse für Bilder und Plugin-Dateien und benannte Volumes.
* **Kein offener Port nach außen:** Ports dürfen nur an `127.0.0.1` gebunden werden, der Zugriff läuft über den Proxy.
* **Keine freie Proxy-Konfiguration:** die `conf` darf nur eine `location /<id>/` auf den eigenen Container enthalten.
* **Kein eigenes Netz:** nur `nw-letto`, und ein **Speicherlimit** ist Pflicht.

## Mehrere Prüfungen

1. **Portal:** Manifest, `yml`, `conf` und das Image werden beim Hochladen geprüft.
2. **Freigabe:** das LeTTo-Team sichtet jede Version von Hand.
3. **Signatur:** der Plugin-Server signiert jedes freigegebene Paket mit Ed25519; der Setup-Service kennt den öffentlichen Schlüssel und lehnt veränderte Pakete ab.
4. **Digest:** das Image wird nur über seinen Digest gezogen. Ein nachträglich überschriebenes Tag wird nicht ausgeliefert.
5. **Setup-Service:** vor jeder Installation und Aktualisierung gelten die Regeln erneut; der Administrator bekommt eine Rückfrage mit den Rechten des Plugins (Speicherlimit, Ports, Verzeichnisse, Variablen).

Ändert ein Administrator Dateien eines installierten Plugins selbst, werden sie bei Aktualisierungen nie stillschweigend überschrieben.

## Missbrauch und Rückruf

* Token gelten nur für ihren Entwickler, laufen ab und sind widerrufbar; sie werden nur als Prüfsumme gespeichert.
* Ein Entwickler kann vom Team **gesperrt** werden, dabei werden alle seine Token widerrufen.
* Größenlimits für Pakete, Upload-Grenzen je Stunde und ein Protokoll (wer hat was wann hochgeladen oder freigegeben) schützen den Katalog.
* Ein **zurückgezogenes** Plugin erscheint in den Setup-Services als zurückgezogen. Das ist der Weg für einen Sicherheitsrückruf.

## Was Entwickler beachten sollen

* Keine Zugangsdaten, Schlüssel oder Tokens im Image, im Paket oder im Quellcode.
* Nur Daten verarbeiten, die ein Plugin für seine Aufgabe braucht; keine Verbindungen ins Internet, die der Anwender nicht erwartet.
* Image klein halten und Abhängigkeiten aktuell; Sicherheitslücken in einer veröffentlichten Version über eine neue Version schließen oder die alte zurückziehen.
