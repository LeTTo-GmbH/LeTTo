# Mein Profil

Auf dieser Seite werden die Daten des aktuell angemeldeten Benutzers angezeigt und das eigene Passwort kann geändert werden.

![Mein Profil](mein-profil-uebersicht.png)

## Benutzerinformationen

![Benutzerinformationen](detail-benutzerinformationen.png)

Angezeigt werden unter anderem **Schule**, **Server**, **Name**, **Benutzer/Login**, **Rolle** und die für den Benutzer verfügbaren **Token-Rollen**. Diese Angaben dienen vor allem zur Kontrolle, mit welchem Benutzer und welchen Berechtigungen LeTTo gerade verwendet wird.

## Passwort ändern

![Passwort ändern](detail-passwort-aendern.png)

Für eine Passwortänderung werden das **alte Passwort**, das **neue Passwort** und die **Wiederholung des neuen Passworts** eingegeben. Mit **Passwort ändern** wird die Änderung gespeichert. Die Wiederholung verhindert Tippfehler beim Festlegen des neuen Passworts.

Unter dem Feld für das neue Passwort stehen die Regeln der Schule (Mindestlänge, keine bekannten oder persönlichen Passwörter). Erfüllt das neue Passwort sie nicht, nennt die Meldung den Grund und nichts wird gespeichert. Nach zu vielen falschen alten Passwörtern gilt eine kurze Wartezeit. Einzelheiten: [Passwortregeln und Wartezeit](../Passwort-Richtlinie/index.md).

## E-Mail-Adresse

In der LeTTo-App zeigt das Profil die Karte **E-Mail-Adresse**: eingetragene Adresse, ob sie bestätigt ist, und den Knopf **Bestätigungslink senden**. Nur mit bestätigter Adresse kann man ein vergessenes Passwort selbst zurücksetzen, siehe [Passwort vergessen und E-Mail-Adresse bestätigen](../Passwort-vergessen/index.md).

## Token-Refresh

Mit **Token-Refresh** wird gesteuert, wann und ob man automatisch aus der Anwendung abgemeldet wird.

![Token-Refresh](token-refresh.png)

* **Immer**: Der Token wird immer automatisch erneuert, man wird auch nach längerer Inaktivität nicht abgemeldet. Voraussetzung ist, dass der PC bzw. das Mobiltelefon nicht ausgeschaltet wird.
* **Sichtbar**: Solange die Seite der Anwendung geöffnet bleibt und der Tab des Browsers nicht verlassen wird, bleibt man angemeldet.
* **Aktiv**: Innerhalb der letzten 10 Minuten muss auf der Seite eine Aktivität erfolgt sein (Mausbewegung, Eingaben, ...), um angemeldet zu bleiben.
