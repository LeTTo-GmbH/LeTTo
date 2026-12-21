# Anmeldearten je Rolle

Mit SSO kann sich ein LeTTo-Benutzer auf mehreren Wegen anmelden: mit dem **LeTTo-Passwort**, mit **Google** und mit **Microsoft** (später
auch mit **ID Austria**). Server und Schule legen je Rolle (**Schüler**, **Lehrer**, **Administratoren**) fest, welche dieser
**Anmeldearten** erlaubt sind und welche **Arten des zweiten Faktors** (Passkey, Authenticator-App) neu eingerichtet werden dürfen.

Typische Einstellungen:

* Lehrer melden sich nur noch über das Microsoft-Konto der Schule an, nicht mehr mit dem LeTTo-Passwort.
* Schüler verwenden nur Microsoft, nicht ihr privates Google-Konto.
* Als zweiter Faktor sind nur Passkeys erlaubt.

> **Ab Werk ist alles erlaubt.** Nach einem Update ohne neue Einstellungen funktioniert jede bisherige Anmeldung unverändert.

> **Stand:** Version 1.3. Die Einstellungen gibt es nur, wenn [SSO](../index.md) auf dem Server eingeschaltet ist. Die Faktorarten gelten nur
> mit eingeschaltetem [zweiten Faktor](../Zweiter-Faktor/index.md).

## Drei Ebenen: nur einschränken

| Ebene | Wo | Was |
|---|---|---|
| Server | Setup-Service → **Konfiguration → SSO-Anbieter** | eingerichtete Anbieter, erlaubte Faktorarten, Rollen ohne Passwort-Anmeldung – für alle Schulen |
| Schule | LeTTo-App → **Benutzer** im Admin-Modus, Knopf **Anmeldearten je Rolle**; oder Setup-Service → [Schulkonfiguration](../../Schulkonfiguration/index.md), Reiter **Benutzer**, Karte **Anmeldearten je Rolle** | schränkt je Rolle weiter ein |
| Benutzer | Profil, Seite **Zweiter Faktor** | wählt aus dem, was erlaubt ist |

Die Schule kann nur verbieten, was der Server erlaubt; was der Server sperrt, kann sie nicht erlauben. Regeln:

* **Mehrere Rollen:** Es gilt die strengste. Ein Lehrer, der auch Administrator ist, darf nur, was beide Rollen erlauben.
* **Mindestens eine Anmeldeart:** Jeder Rolle muss mindestens eine Anmeldeart bleiben (mit zweitem Faktor auch mindestens eine Faktorart).
  Sonst wird nicht gespeichert. Bliebe durch eine spätere Änderung am Server nichts übrig, bleibt das Passwort erlaubt – niemand wird
  ausgesperrt.
* **Ausnahmen:** Eine [dauerhafte Ausnahme](../Zweiter-Faktor/index.md#ausnahme-für-einzelne-benutzer) und die
  [befristete Freigabe](../Zweiter-Faktor/index.md#passwort-login-befristet-freigeben) erlauben dem Benutzer die Anmeldung mit Passwort
  wieder.
* Jede Änderung steht im [Protokoll](../Zweiter-Faktor/index.md#protokoll) der Schule (Aktionen „Anmeldearten“ bzw. „Faktorarten“).

## Für Benutzer

### Anmeldung mit Passwort nicht erlaubt

Ist für die eigene Rolle die Anmeldung mit Passwort nicht erlaubt, gilt nach dem richtigen Passwort:

* **Noch kein Google- oder Microsoft-Konto verknüpft:** LeTTo zeigt die Seite **Konto verknüpfen** mit den erlaubten Anbietern. Nach der
  Anmeldung dort ist das LeTTo-Konto verknüpft und man ist angemeldet. Ab dann meldet man sich über **Mit Microsoft anmelden** (bzw. Google) an.
  Das gilt auf der Login-Seite und in der LeTTo-App gleich. Auch ein temporäres Passwort vom Lehrer führt nur noch zum Verknüpfen.
* **Konto schon verknüpft:** Hinweis, sich über Google bzw. Microsoft anzumelden.

Das Passwort bleibt gespeichert, kann aber nicht mehr zur Anmeldung verwendet werden. Ein eigenes Passwort lässt sich nicht mehr setzen, und
**Passwort vergessen** schickt keinen Link. Wer keinen Zugang zu einem Anbieter hat, bekommt vom Schuladmin (Schüler auch von einer Lehrkraft)
eine [befristete Freigabe](../Zweiter-Faktor/index.md#passwort-login-befristet-freigeben).

Ein Wechsel der Einstellung braucht nichts vom Benutzer: Wer sich bisher mit Passwort angemeldet hat, wird beim nächsten Login einmal zum
Verknüpfen geführt.

### Anbieter nicht erlaubt

Meldet sich jemand mit einem für seine Rolle nicht erlaubten Anbieter an (z. B. Schüler mit Google), lehnt LeTTo die Anmeldung mit einem
Hinweis ab. Im Profil lässt sich ein solcher Anbieter nicht verknüpfen; die Seite **Konto verknüpfen** bietet ihn nicht an.

### Faktorarten

Auf der Seite [Zweiter Faktor](../Zweiter-Faktor/index.md#faktoren-verwalten-seite-zweiter-faktor) lassen sich nur erlaubte Arten neu
einrichten. Ein schon eingerichteter Faktor einer nicht mehr erlaubten Art **gilt weiter** und ist mit einem Hinweis markiert; er lässt sich
löschen. Wiederherstellungscodes sind immer möglich.

## Für Schuladmins

In der **LeTTo-App**, **Benutzer** im Admin-Modus, öffnet der Knopf **Anmeldearten je Rolle** eine Tabelle: Zeilen sind die Rollen, Spalten
die Anmeldearten des Servers (Passwort und eingerichtete Anbieter) und – mit zweitem Faktor – die Faktorarten. **Häkchen = erlaubt.**

* Sperrt der Server das Passwort einer Rolle, ist das Häkchen fest und mit **vom Server vorgegeben** markiert.
* Anbieter, die der Server nicht eingerichtet hat, erscheinen nicht. Eine Sperre dafür bleibt gespeichert und gilt, sobald der Anbieter
  eingerichtet wird.
* Die [Pflicht zum zweiten Faktor](../Zweiter-Faktor/index.md#pflicht-je-rolle) ist eine eigene Einstellung und bleibt beim Speichern
  unverändert.

Bevor das Passwort einer Rolle gesperrt wird: Die Benutzer brauchen ein Konto beim erlaubten Anbieter (bei Microsoft z. B. das Schulkonto im
Tenant der Schule, siehe [Microsoft-Anmeldung freischalten](../Zweiter-Faktor/index.md#microsoft-anmeldung-für-die-schule-freischalten)).

## Für den Administrator des Servers

### Einstellungen am Server

Unter **Konfiguration → SSO-Anbieter → Allgemein**:

* **Erlaubte Arten des zweiten Faktors:** Passkey und Authenticator-App (`.env` `SSO_FACTORS`, ab Werk beide). Mit eingeschaltetem zweiten
  Faktor muss mindestens eine angehakt bleiben.
* **Keine Anmeldung mit Passwort für:** Rollen, die sich an allen Schulen nur über einen Anbieter anmelden (`SSO_PASSWORD_DENY_ROLES`, ab Werk
  leer). Wirkt nur mit SSO und mindestens einem eingerichteten Anbieter.

Welche Anbieter es gibt, ergibt sich aus den eingerichteten Anbietern (Google, Microsoft). Speichern startet den Login-Service neu. Der
Login-Service liest die Werte aus `docker-service-login.yml` (`sso_factors`, `sso_password_deny_roles`). Stammt die Datei aus einer älteren
Version, kommen die Einträge mit dem nächsten Update des Login-Service bzw. mit **yml aktualisieren**.

### Einstellungen einer Schule

Im **Cockpit** der Schule, Reiter **Benutzer**, Karte **Anmeldearten je Rolle**: dieselbe Tabelle wie für den Schuladmin. Änderungen stehen
im Protokoll der Schule mit der Rolle `global`.

### Anbieter im ID-Token

Damit der Login-Service den Anbieter einer SSO-Anmeldung kennt, legt das Setup-Service im Keycloak-Client `letto-login` den Mapper
`identity_provider` an (Sitzungsnotiz → Claim im ID-Token): bei jedem Start des Setup-Service, sobald Keycloak bereit ist, und beim Speichern der
SSO-Anbieter. Nach einem Update ist er also ohne Zutun da. Fehlt der Claim trotzdem (Keycloak nicht erreichbar), werden alle Anbieter wie
bisher zugelassen.

## Schnittstelle

| Aktion | Aufruf |
|---|---|
| Richtlinie lesen (Schuladmin) | `GET /login/api/admin/sso_admin_policy` |
| Anmelde- und Faktorarten speichern (Schuladmin) | `POST /login/api/admin/sso_admin_policy` mit `{"roles":[…],"deniedMethods":{"student":["password","google"]},"deniedFactors":{"teacher":["totp"]}}` |
| Richtlinie einer Schule (globaler Administrator) | `GET /login/api/global/sso_global_policy?school=…`, `POST` mit zusätzlich `"school":"…"` |

Gespeichert werden **Sperren** (`deniedMethods`, `deniedFactors`), damit neue Anbieter oder Faktorarten ohne Zutun erlaubt sind. Fehlt eine der
beiden Maps oder ist sie `null`, bleibt sie unverändert; `roles` ist die [Pflicht je Rolle](../Zweiter-Faktor/index.md#pflicht-je-rolle).
Werte: Anmeldearten `password`, `google`, `microsoft`, `idaustria`; Faktorarten `passkey`, `totp`. Die Antwort beim Lesen enthält zusätzlich
`availableMethods`, `availableFactors`, `serverPasswordDenyRoles` und das Ergebnis je Rolle in `allowedMethods` bzw. `allowedFactors`.
Abgewiesen wird mit `sso.error.policy.nomethod` bzw. `sso.error.policy.nofactor` (einer Rolle bliebe nichts).

**Anmeldung mit Passwort** (`POST /login/api/open/jwtlettologin`): Ist das Passwort für die Rolle gesperrt, kommt bei richtigem Passwort kein
Token, sondern `"message": "password login denied: link sso account"` mit `redirectUri` (Seite „Konto verknüpfen“, einmalig, 10 Minuten) bzw.
`"password login denied: sign in with sso"`. `/login/open/setpassword` antwortet dann mit `sso`.

## siehe auch

* [Keycloak (SSO)](../index.md): Installation, Anbieter, Variablen
* [Zweiter Faktor (2FA)](../Zweiter-Faktor/index.md): Pflicht je Rolle, Ausnahmen, Freigabe
* [Passwort vergessen](../../../../Konfiguration/Passwort-vergessen/index.md)
