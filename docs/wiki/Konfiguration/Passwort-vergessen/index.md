# Passwort vergessen und E-Mail-Adresse bestätigen

Wer sein Passwort vergessen hat, kann sich selbst einen Link schicken lassen und damit ein neues Passwort setzen – ohne Lehrer oder
Administrator. Voraussetzung ist eine **bestätigte E-Mail-Adresse**: Nur an eine Adresse, deren Besitz der Benutzer mit einem Link nachgewiesen
hat, schickt LeTTo einen Link zum Zurücksetzen.

> **Stand:** Version 1.3, für Benutzer der Schulen (LeTTo-Private hat eine eigene Verwaltung). Alles hier wird nur angeboten, wenn der
> Administrator des Servers den [Mail-Versand geprüft](../../Administration/Setup-Service/E-Mail/index.md#zustand-des-mail-versands) hat.

## E-Mail-Adresse bestätigen

Die E-Mail-Adresse eines Benutzers trägt die Schule ein (Benutzerverwaltung, Import). Eine eingetragene Adresse ist zunächst **unbestätigt**.

1. In der LeTTo-App das **Profil** öffnen. Die Karte **E-Mail-Adresse** zeigt die Adresse und ob sie bestätigt ist.
2. **Bestätigungslink senden** anklicken. LeTTo schickt eine Mail an die Adresse.
3. In der Mail auf **E-Mail-Adresse bestätigen** klicken und auf der Seite, die sich öffnet, den Knopf **E-Mail-Adresse bestätigen** drücken.
   (Erst der Knopf bestätigt – manche Mailprogramme öffnen Links zur Vorschau selbst.)
4. Im Profil steht danach **bestätigt am …**.

Gut zu wissen:

* Der Link ist **24 Stunden** gültig und nur einmal verwendbar.
* Solange die Adresse unbestätigt ist, erinnert die App nach der Anmeldung einmal daran (Knopf **Zum Profil** oder **Später**).
* Ändert die Schule die Adresse, gilt sie wieder als unbestätigt. Wird eine neue Adresse bestätigt, bekommt die bisher bestätigte Adresse eine
  Hinweis-Mail.
* Importierte Adressen sind immer unbestätigt, bis der Benutzer sie selbst bestätigt.

## Passwort vergessen

1. Auf der Anmeldeseite (LeTTo-App oder Login-Seite des Servers) **Passwort vergessen?** anklicken. In der App zuerst die Schule wählen, wenn es
   mehrere gibt.
2. Den **Benutzernamen** eingeben und **Link anfordern**.
3. LeTTo antwortet immer gleich: „Wenn es den Benutzer gibt und er eine bestätigte E-Mail-Adresse hat, wurde ein Link gesendet.“ So lässt sich
   nicht ausprobieren, welche Benutzernamen es gibt.
4. In der Mail auf **Neues Passwort setzen** klicken, das neue Passwort zweimal eingeben und speichern. Es muss die
   [Passwortregeln](../Passwort-Richtlinie/index.md) erfüllen (Schüler mindestens 10, Lehrer und Administratoren 12 Zeichen); die Seite zeigt
   die Mindestlänge an.

Danach gilt:

* Das **alte Passwort** gilt nicht mehr.
* Der Benutzer ist auf **allen Geräten in der LeTTo-App abgemeldet** (gespeicherte Anmeldungen werden gelöscht).
* An die Adresse geht eine Hinweis-Mail **Passwort geändert**. Wer das nicht selbst war, wendet sich an die Schule.
* Ein eingerichteter [zweiter Faktor](../../Administration/Setup-Service/Keycloak/Zweiter-Faktor/index.md) **bleibt** – die nächste Anmeldung
  verlangt ihn wie bisher.

Der Link ist **2 Stunden** gültig und nur einmal verwendbar; ein neu angeforderter Link macht den vorigen ungültig. Tippfehler beim neuen
Passwort verbrauchen den Link nicht.

### Wer keinen Link bekommt

* Benutzer **ohne bestätigte** E-Mail-Adresse.
* **LDAP-Benutzer** (Anmeldung über das Verzeichnis der Schule, Active-Directory-Name eingetragen) – ihr Passwort verwaltet die Schule.
* Gesperrte Benutzer.
* Benutzer einer Rolle, die der Server oder die Schule [ausgeschlossen](#einschränkung-je-rolle) hat.
* Benutzer einer Rolle, die sich nur über Google bzw. Microsoft anmelden darf
  ([Anmeldearten je Rolle](../../Administration/Setup-Service/Keycloak/Anmeldearten/index.md)) – die Login-Seite der App weist darauf hin.

In diesen Fällen setzt wie bisher ein Lehrer oder Administrator das Passwort neu.

## Grenzen gegen Missbrauch

* Je Benutzer höchstens **ein Link in 5 Minuten** und **5 am Tag** (Bestätigung und Passwort zusammen).
* Je IP-Adresse höchstens **20 Links in der Stunde**.
* Dazu kommen die Grenzen des Servers für alle Mails (Standard 60 in der Stunde, 10 Sekunden Abstand), siehe
  [Setup-Service: E-Mail](../../Administration/Setup-Service/E-Mail/index.md#grenzen). Links haben Vorrang vor anderen Mails.

## Einschränkung je Rolle

Ob „Passwort vergessen“ für Schüler, Lehrer oder Administratoren möglich ist, legen zwei Stellen fest – wie bei der
[Pflicht zum zweiten Faktor](../../Administration/Setup-Service/Keycloak/Zweiter-Faktor/index.md#pflicht-je-rolle):

| Wer | Wo | Wirkung |
|---|---|---|
| Administrator des Servers | Setup-Service → [Konfiguration → E-Mail](../../Administration/Setup-Service/E-Mail/index.md#passwort-vergessen), Feld **Ohne Link für die Rollen** | Mindestvorgabe für alle Schulen des Servers (`.env` `PASSWORD_RESET_DENY_ROLES`) |
| Administrator des Servers für eine Schule | Setup-Service → [Schulkonfiguration](../../Administration/Setup-Service/Schulkonfiguration/index.md), Tab **Benutzer**, Karte **Passwort vergessen: ausgeschlossene Rollen** | zusätzliche Rollen dieser Schule |
| Schuladministrator | LeTTo-App → [Benutzer](../Benutzer/index.md) im Admin-Modus, Knopf **Passwort vergessen: Rollen** | zusätzliche Rollen der eigenen Schule |

Die Schule kann nur **weitere Rollen ausschließen**; Rollen der Server-Vorgabe sind fest angehakt. Standard: für alle möglich. Hat jemand mehrere
Rollen, reicht eine ausgeschlossene.

Zurück zur Übersicht: [Konfiguration](../index.md)
