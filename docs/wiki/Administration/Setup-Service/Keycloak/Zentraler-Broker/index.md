# Zentraler SSO-Broker (sso.letto.at)

Für die [Anmeldung über SSO](../index.md) mit Google oder Microsoft muss der Server bei diesen Anbietern als App registriert sein.
Statt dass jede Schule eine eigene App anlegt ([Registrierungsdaten](../Registrierungsdaten/index.md)), kann sich ein LeTTo-Server über den
**zentralen SSO-Broker** der LeTTo GmbH anmelden: Nur `sso.letto.at` ist bei Google und Microsoft registriert, die Server melden sich dort
mit einem eigenen Zugang an.

> **Stand:** Version 1.3, in Entwicklung. Der Broker-Modus ist im Setup-Service umgesetzt und lokal getestet. Auf `sso.letto.at` ist der
> Realm `letto` des Brokers eingerichtet (17.12.2026), Google angebunden (17.12.2026, Google-Cloud-Projekt „LeTTo SSO“ der LeTTo GmbH, in Produktion) und Microsoft angebunden (18.12.2026, App „LeTTo“ im Entra-Mandanten `lettogmbh.onmicrosoft.com` der LeTTo GmbH,
> mehrinstanzenfähig, nur Arbeits- und Schulkonten).

## Ablauf

```text
Browser ─► Login-Service ─► Keycloak des Servers (letto-keycloak) ─► sso.letto.at ─► Google / Microsoft
                                     │
                                     └─ zweiter Faktor (Authenticator-App) wird hier abgefragt
```

* Der Login-Service und der Keycloak des Servers arbeiten genau wie bei eigenen Apps. Nur die Anbieter `google` und `microsoft` im Keycloak des
  Servers zeigen nicht direkt auf Google bzw. Microsoft, sondern auf den Broker. Der Broker springt ohne eigene Auswahlseite gleich zum
  gewählten Anbieter weiter.
* Der **zweite Faktor** bleibt immer im Keycloak des Servers (siehe [Zweiter Faktor](../Zweiter-Faktor/index.md)). Der Broker kennt weder Faktoren
  noch Passwörter noch Rollen.
* Rollen, Schule und Rechte kommen wie immer aus LeTTo. Die erste Anmeldung mit einem Google- oder Microsoft-Konto verlangt die einmalige
  Bestätigung mit dem LeTTo-Passwort.
* **Abmelden:** Wer sich in LeTTo abmeldet, wird im Keycloak des Servers abgemeldet. Dieser meldet die Sitzung auch beim Broker ab, der nächste
  SSO-Login verlangt also wieder die Anmeldung beim Anbieter.
* **Microsoft-Schulen brauchen je nach Einstellung einmal die Zustimmung ihres Administrators.** Die LeTTo GmbH ist bei Microsoft als
  Herausgeber der App „LeTTo“ überprüft. Ob Benutzer der App selbst zustimmen dürfen, legt aber jede Schule in ihrem Microsoft-Mandanten fest.
  Ist es gesperrt, erscheint bei der ersten Anmeldung „Administratorgenehmigung erforderlich“. Der IT-Administrator der Schule stimmt dann
  einmal für die ganze Schule zu, indem er als Administrator seines Microsoft-Mandanten diese Adresse öffnet:
  `https://login.microsoftonline.com/organizations/adminconsent?client_id=97254a09-a010-4478-be98-6ba979bd44c9`
* **Mehrstufige Anmeldung bei Microsoft:** Weist Microsoft eine erfolgte MFA aus, gibt der Broker das an den Server weiter, und LeTTo fragt
  den eigenen Code nicht noch einmal ab (siehe [Zweiter Faktor](../Zweiter-Faktor/index.md#mehrstufige-anmeldung-bei-microsoft)).

## Einrichtung am Server

1. Beim Administrator des Brokers (LeTTo GmbH) einen **Freigabe-Code** anfordern. Er gilt für **einen** Server, nur einmal und nur einige Tage.
2. Im Setup-Service unter **Konfiguration → SSO-Anbieter** im Abschnitt **Zentraler SSO-Broker**:
   * **Adresse des Brokers** prüfen, normalerweise `https://sso.letto.at/auth/realms/letto`,
   * den **Freigabe-Code** eintragen,
   * **Am Broker registrieren** drücken. Der Server legt sich damit am Broker selbst an (Dynamic Client Registration). Danach zeigt die Seite
     „registriert als … bei …“. Der Freigabe-Code wird nicht gespeichert.
3. Im Abschnitt **Allgemein** bei **Anmeldung über** den Modus **Zentraler SSO-Broker der LeTTo GmbH (sso.letto.at)** wählen.
4. Bei Google und Microsoft nur **eingeschaltet** wählen. Client-ID und Geheimnis kommen aus der Registrierung und werden nicht eingetragen.
5. **Speichern.** Das Setup-Service stellt die Anbieter im Keycloak des Servers auf den Broker um und startet den Login-Service neu.

Ist der Server schon registriert, fragt **Am Broker registrieren** vorher nach und entfernt die bisherige Registrierung am Broker.

### Fehlermeldungen

| Meldung | Ursache |
|---|---|
| Der Freigabe-Code fehlt, ist ungültig, abgelaufen oder wurde schon verwendet. | Neuen Code beim Administrator des Brokers anfordern. |
| Der Broker ist nicht erreichbar. | Adresse prüfen, ausgehende Verbindungen des Servers zu `sso.letto.at` (Port 443) prüfen. |
| Der Server ist noch nicht am Broker registriert. | Den Modus erst nach der Registrierung wählen. |
| Die Registrierung am Broker ist fehlgeschlagen. | Details stehen im Log des Setup-Service. |
| Microsoft: „Administratorgenehmigung erforderlich“ (bei der Anmeldung eines Benutzers) | Die Schule erlaubt keine Zustimmung durch Benutzer. Ein Administrator des Microsoft-Mandanten der Schule stimmt einmal für alle zu, siehe [Microsoft-Anmeldung für die Schule freischalten](../Zweiter-Faktor/index.md#microsoft-anmeldung-für-die-schule-freischalten). |

## Wechsel zwischen eigenen Apps und Broker

Der Modus kann jederzeit gewechselt werden, beide Einstellungen bleiben gespeichert.

* **Google-Verknüpfungen bleiben erhalten.** Der Broker gibt die Kennung des Google-Kontos unverändert weiter, Benutzer melden sich nach dem
  Wechsel ohne neue Bestätigung an.
* **Microsoft-Verknüpfungen bleiben nicht erhalten.** Microsoft vergibt je App eine andere Kennung. Benutzer bestätigen nach dem Wechsel
  einmal mit ihrem LeTTo-Passwort, danach gilt die neue Verknüpfung.
* Der zweite Faktor ist vom Wechsel nicht betroffen, er liegt im Keycloak des Servers.

## Für den Betreiber des Brokers

Der Broker ist ein Keycloak im Projekt `letto-zentral` auf `sso.letto.at`. Realm und Anbindungen verwaltet das Skript
`scripts/sso-realm.py` (als root im Projektordner, liest die Zugangsdaten aus der `.env`):

| Aufruf | Wirkung |
|---|---|
| `scripts/sso-realm.py ensure` | Realm `letto` mit Google und Microsoft anlegen bzw. auf den Sollzustand bringen (beliebig oft) |
| `scripts/sso-realm.py token [TAGE]` | Freigabe-Code für **einen** neuen Server (einmal verwendbar, Standard 7 Tage) |
| `scripts/sso-realm.py clients` | angebundene Server anzeigen |
| `scripts/sso-realm.py remove CLIENT_ID` | Anbindung eines Servers entfernen; er kann sich danach nicht mehr über den Broker anmelden |

Der Broker nimmt nur Rücksprungadressen an, die der Server bei der Registrierung angegeben hat; ein Server kann keine Anmeldung über die
Adresse eines anderen Servers abschließen. Welche Adressen ein Server bei der Registrierung angibt, prüft der Broker nicht – der Schutz ist
der Freigabe-Code: ihn nur für den Server erzeugen und weitergeben, für den er gedacht ist. Ein registrierter Server erhält am Broker keine
Admin-Rechte und kann die Einträge anderer Server weder lesen noch ändern.

**Ausfall des Brokers:** Die Login-Seite der Server fragt vor der Weiterleitung zu Google bzw. Microsoft ab, ob der Broker antwortet. Antwortet
er nicht, bleibt sie mit dem Hinweis „Der SSO-Dienst ist derzeit nicht erreichbar …“ stehen. Die Anmeldung mit Benutzername und Passwort
funktioniert weiter.

Die Google- und Microsoft-Apps des Brokers
trägt der Betreiber in der `.env` von `letto-zentral` ein (`SSO_GOOGLE_*`, `SSO_MICROSOFT_*`).

Für den MFA-Nachweis von Microsoft fordert die Microsoft-App des Brokers den optionalen Anspruch `amr` im ID-Token an (Entra ID →
App-Registrierungen → Manifest, unter `optionalClaims.idToken` einen Eintrag mit `"name": "amr"` ergänzen). Die Auswahlliste unter
*Tokenkonfiguration* bietet `amr` nicht an, danach steht er dort mit einem Warndreieck – das ist in Ordnung, Microsoft liefert ihn trotzdem
(`["pwd","mfa"]` nach einer MFA). `ensure` legt dazu am Anbieter `microsoft` den Mapper `upstream-amr` an, der
dem Broker-Konto bei jeder Anmeldung die Rolle `letto-upstream.mfa` gibt oder entzieht. Der Standard-Scope `letto-upstream-amr` gibt sie
als Claim `upstream_amr` = `mfa` an alle Server weiter. Der Client `letto-upstream` trägt nur diese Rolle und dient nicht zur Anmeldung.

## Variablen in der .env des Servers

| Variable | Bedeutung |
|---|---|
| `SSO_MODE` | `local` = eigene Apps bei Google und Microsoft (Standard), `broker` = Anmeldung über den zentralen Broker |
| `SSO_BROKER_URL` | Realm des Brokers (Standard `https://sso.letto.at/auth/realms/letto`) |
| `SSO_BROKER_CLIENT_ID`, `SSO_BROKER_CLIENT_SECRET` | Zugang des Servers am Broker, setzt das Setup-Service bei der Registrierung |
| `SSO_BROKER_REGISTRATION_URI`, `SSO_BROKER_REGISTRATION_TOKEN` | Verwaltung der eigenen Registrierung (Ändern, Entfernen), setzt das Setup-Service |

Die Werte nicht von Hand ändern und nicht weitergeben. Für einen neuen Server immer neu registrieren, nicht die Werte eines anderen Servers kopieren.

## Datenschutz

Der Broker speichert je Google- bzw. Microsoft-Konto ein Konto mit der Kennung des Anbieters, Name und E-Mail-Adresse, wie sie der Anbieter
liefert. Rollen, Schulen und Ergebnisse aus LeTTo kennt er nicht. Am Server wird wie bisher nur die Kennung und die bestätigte E-Mail-Adresse
zur Verknüpfung gespeichert.

**Speicherdauer:**

* **Broker:** `sso-realm.py cleanup 30` löscht täglich (Cron auf `sso.letto.at`) Konten ohne aktive Sitzung, die älter als 30 Tage sind.
  Das ist unbedenklich: Die Server kennen ein Konto nur über die Kennung bei Google bzw. Microsoft; bei der nächsten Anmeldung entsteht
  es mit derselben Kennung neu, die Verknüpfungen bleiben gültig.
* **Server:** Der Login-Service löscht 15 Minuten nach dem Start und danach alle 24 Stunden die SSO-Daten von Benutzern, die es in der
  Schule nicht mehr gibt (Konto im lokalen Keycloak mit den zweiten Faktoren, Verknüpfungen, Einstellungen), und Einträge im Protokoll
  der Freigaben, die älter als 365 Tage sind. Gelöscht wird nur, wenn der Data-Service den Benutzer ausdrücklich nicht kennt;
  archivierte Benutzer behalten ihre Daten. Fehlen in einer Schule auf einmal mehr als die Hälfte der Benutzer mit SSO-Daten
  (zB. nach einer falsch eingespielten Datenbank), wird diese Schule übersprungen und eine Warnung ins Log geschrieben.

## siehe auch

* [Keycloak (SSO)](../index.md): Installation, Anmeldung über SSO, Variablen
* [Zweiter Faktor](../Zweiter-Faktor/index.md)
* [Registrierungsdaten für Google und Microsoft besorgen](../Registrierungsdaten/index.md) (eigene Apps)
