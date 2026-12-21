# Benutzer

Die Benutzerverwaltung dient zum Suchen, Auswählen und – abhängig von der eigenen Rolle – Bearbeiten von Benutzern. Administratoren können außerdem neue Benutzer anlegen.

![Benutzerverwaltung](benutzerverwaltung-uebersicht.png)

## Benutzersuche

![Benutzersuche](detail-benutzersuche.png)

Die Suche kann über **Login-Name**, **Active-Directory-Login**, **Nachname**, **Vorname**, **Klasse**, optional **Schuljahr** sowie eine **Eingrenzung/Rolle** erfolgen. **Suchen** führt die Abfrage aus. **Neuer Benutzer** öffnet den Dialog zum Anlegen eines Benutzers. Im Admin-Modus legt **Passwort vergessen: Rollen** fest, welche Rollen der Schule bei „Passwort vergessen“ keinen Link bekommen (siehe [Passwort vergessen](../Passwort-vergessen/index.md#einschränkung-je-rolle)).

**Wichtig:** Das Schuljahr ist bereits mit dem aktuellen Schuljahr vorausgefüllt. Um Benutzer zu finden, die nicht dem aktuellen Schuljahr zugeordnet sind, das Schuljahr auf **--Bitte Schuljahr auswählen--** stellen.

## Ergebnisliste und Auswahl

Benutzer ohne Nachname werden ebenfalls angezeigt. Jede Zeile besitzt eine Checkbox. Über die Checkbox im Tabellenkopf können alle sichtbaren Treffer ausgewählt werden. Mehrere ausgewählte Benutzer können gemeinsam bearbeitet werden.

![Mehrfachauswahl – Passwort](detail-mehrfachauswahl-passwort.png)

**Passwort neu setzen** vergibt für die markierten Benutzer ein neues Passwort. Das Passwort wird im Eingabefeld erfasst und mit **Zuordnen** übernommen.

![Mehrfachauswahl – Klasse](detail-mehrfachauswahl-klasse.png)

**Zu Klasse hinzufügen** ordnet die markierten Benutzer der ausgewählten Klasse zu. Dies ist besonders hilfreich, wenn bereits vorhandene Schüler in eine weitere bzw. neue Klasse übernommen werden sollen. **E-Mail-Adressen** stellt die E-Mail-Adressen der Auswahl für weitere Verwendung bereit.

## Aktionen pro Benutzer

![Aktionen pro Benutzer](detail-benutzeraktionen.png)

Das **Stift-Symbol** öffnet [Benutzer anlegen/bearbeiten](Dialoge/Benutzer-bearbeiten/index.md). Je nach Berechtigung stehen zusätzlich **Abmelden** und **Als Benutzer anmelden / Rolle wechseln** zur Verfügung.

Im Dialog eines Benutzers zeigt die Karte **Anmeldung** (mit SSO: **Anmeldung mit SSO und zweiter Faktor**) auch Fehlversuche und eine laufende Wartezeit; mit **Wartezeit aufheben** ist sie sofort vorbei, siehe [Passwortregeln und Wartezeit](../Passwort-Richtlinie/index.md#wartezeit-aufheben). Im Admin-Modus stellt der Knopf **Passwort: Richtlinie und „vergessen“** die ausgeschlossenen Rollen für „Passwort vergessen“ und die [Kennwortrichtlinie der Schule](../Passwort-Richtlinie/index.md#einstellungen) ein. Mit SSO am Server gibt es dort außerdem die Knöpfe **Pflicht zum zweiten Faktor** ([Pflicht je Rolle](../../Administration/Setup-Service/Keycloak/Zweiter-Faktor/index.md#pflicht-je-rolle)) und **Anmeldearten je Rolle** (erlaubte Anbieter, Passwort und Faktorarten, siehe [Anmeldearten je Rolle](../../Administration/Setup-Service/Keycloak/Anmeldearten/index.md)).

> Beim Bearbeiten personenbezogener Daten sind die geltenden Datenschutzbestimmungen zu beachten.
