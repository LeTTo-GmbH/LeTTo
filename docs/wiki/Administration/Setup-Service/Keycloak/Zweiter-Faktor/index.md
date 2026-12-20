# Zweiter Faktor (2FA) bei der Anmeldung über SSO

Wer sich mit Google oder Microsoft bei LeTTo anmeldet ([Anmeldung über SSO](../index.md)), kann zusätzlich einen **zweiten Faktor** verlangen:
einen Einmalcode aus einer Authenticator-App (TOTP, z. B. Microsoft Authenticator, Google Authenticator, FreeOTP). Der Code kommt **nach** der
Anmeldung beim Anbieter. Er ersetzt sie nicht.

> **Stand:** Version 1.3, in Entwicklung. Der zweite Faktor gilt **nur für den Weg über SSO**. Die Anmeldung mit LeTTo-Benutzername und Passwort
> hat noch keinen zweiten Faktor. Der Server kann sie deshalb für Benutzer mit eingerichtetem Faktor sperren, mit befristeter Freigabe für Notfälle
> (siehe [unten](#passwort-login-sperren-und-freigeben), ab Werk aus). Ein erzwungener zweiter Faktor beim Start eines Tests folgt in einem späteren Schritt.

> **Zentraler Schalter:** Der Administrator des Servers kann den zweiten Faktor (und SSO insgesamt) im Setup-Service für alle Benutzer aus- und einschalten
> (Konfiguration → SSO-Anbieter → Allgemein, siehe [Keycloak](../index.md)). Ist er aus, gibt es in Profil und App keine Einstellung dazu und es wird kein Code verlangt.

## Für Benutzer

### Zweiten Faktor einschalten

Der zweite Faktor wird im **Profil** ein- und ausgeschaltet (in der LeTTo-App im Profil, Karte „Anmeldung mit Google oder Microsoft (SSO)“;
im bisherigen Main über das Schlüssel-Symbol in der Werkzeugleiste, Seite „Anmeldung und Sicherheit“):

1. Zuerst muss ein SSO-Konto verknüpft sein (Abschnitt „Anmeldung über SSO“, Knopf **Mit Google verknüpfen** bzw. **Mit Microsoft verknüpfen**).
2. **Zweiten Faktor verlangen** wählen.
3. Beim **nächsten** Login über SSO zeigt Keycloak nach der Anmeldung beim Anbieter die Einrichtung:
   * Authenticator-App öffnen und den **QR-Code** scannen (oder den angezeigten Schlüssel eintippen),
   * den angezeigten **Einmalcode** eingeben,
   * einen **Gerätenamen** vergeben (z. B. „Handy“), damit man den Faktor später erkennt.
4. Danach fragt jeder SSO-Login nach der Anmeldung beim Anbieter nach dem aktuellen Code. Der Code wechselt alle 30 Sekunden und gilt nur einmal.

**Ausschalten:** im Profil **Zweiten Faktor nicht mehr verlangen**. Der eingerichtete Faktor bleibt gespeichert, bei erneutem Einschalten muss er
nicht noch einmal eingerichtet werden.

### Google- und Microsoft-Konto gemeinsam

Der zweite Faktor gilt für den LeTTo-Benutzer, nicht für ein einzelnes Anbieter-Konto. Wer schon ein SSO-Konto mit Faktor hat und ein weiteres
verknüpft (z. B. Microsoft zusätzlich zu Google), meldet sich danach mit beiden Konten mit **demselben** Code an. Beim Verknüpfen führt der
Login-Service dafür die beiden Konten im Keycloak des Servers zusammen. Das gilt auch für Konten, die vor dieser Änderung getrennt verknüpft wurden:
Sie werden bei der nächsten Anmeldung mit dem Konto ohne eigenen Faktor zusammengeführt. Getrennt bleiben ein hinzukommendes Konto, das schon
einen eigenen Faktor hat (der ginge sonst verloren), und zwei Konten desselben Anbieters (z. B. zwei Google-Konten).

Auch die erste Anmeldung mit einem neuen SSO-Konto, bei der man sich einmal mit dem LeTTo-Passwort ausweist, verlangt danach den zweiten Faktor,
wenn er eingeschaltet ist.

### Mehrstufige Anmeldung bei Microsoft

Viele Schulen verlangen bei Microsoft selbst schon eine mehrstufige Anmeldung (MFA, z. B. mit der Microsoft Authenticator-App). Wer sich so
angemeldet hat, wird von LeTTo nicht noch einmal nach dem Code gefragt. Ob Microsoft eine MFA verlangt, stellt der Microsoft-Administrator der
Schule ein, nicht LeTTo. Ohne MFA bei Microsoft fragt LeTTo wie gewohnt den eigenen Code ab.

Das gilt nur bei der Anmeldung über den [zentralen SSO-Broker](../Zentraler-Broker/index.md): Er reicht den Nachweis von Microsoft an den Server
weiter. Der globale Administrator kann es im Setup-Service abschalten (Konfiguration → SSO-Anbieter, „Microsoft-MFA als zweiten Faktor
anrechnen“, `SSO_UPSTREAM_MFA`). Dann verlangt LeTTo nach jeder Microsoft-Anmeldung den eigenen Code. Für die
[Passwort-Sperre](#passwort-login-sperren-und-freigeben) zählt nur ein in LeTTo eingerichteter Faktor.

### Handy verloren oder Code geht nicht

* Wiederherstellungscodes gibt es in dieser Version noch nicht. Wenden Sie sich an den **Administrator Ihrer Schule**, er setzt den zweiten Faktor zurück
  (siehe unten). Danach richten Sie ihn bei der nächsten Anmeldung neu ein.
* Ist auf dem Server die **Passwort-Sperre** eingeschaltet, zeigt die Anmeldung mit Passwort die Meldung, dass ein zweiter Faktor eingerichtet ist.
  Melden Sie sich dann über Google bzw. Microsoft an. Ohne Zugang zum Faktor (z. B. Handy vergessen) kann der Administrator der Schule, für Schüler
  auch ein Lehrer, die Anmeldung mit Passwort für einige Stunden freigeben (siehe [unten](#passwort-login-sperren-und-freigeben)).
* Wenn der Code abgelehnt wird, prüfen Sie die Uhrzeit des Handys (automatische Zeit einschalten) und warten Sie auf den nächsten Code.

## Für Administratoren der Schule

### Microsoft-Anmeldung für die Schule freischalten

Bei der Anmeldung über den [zentralen SSO-Broker](../Zentraler-Broker/index.md) meldet sich der Benutzer bei Microsoft an der App **LeTTo** der
LeTTo GmbH an. Für den Microsoft-Mandanten der Schule ist das eine fremde App. Viele Schulen erlauben ihren Benutzern nicht, einer fremden App
selbst zuzustimmen. Dann zeigt Microsoft nach der Anmeldung statt LeTTo die Seite **„Administratorgenehmigung erforderlich“** („LeTTo benötigt
für den Zugriff auf Ressourcen in Ihrer Organisation Berechtigungen, die nur ein Administrator erteilen kann“). Die Benutzer kommen dann nicht
weiter, auch nicht zum zweiten Faktor.

Abhilfe schafft eine **einmalige Zustimmung durch einen Administrator des Microsoft-Mandanten der Schule** (Rolle *Globaler Administrator*,
*Administrator für Cloudanwendungen* oder *Anwendungsadministrator*). Sie gilt für alle Benutzer der Schule:

1. Als Administrator des Mandanten im Browser diese Adresse öffnen, `<domain>` durch die Microsoft-Domain der Schule ersetzen
   (z. B. `schule.at` oder `schule.onmicrosoft.com`):

   ```
   https://login.microsoftonline.com/<domain>/adminconsent?client_id=97254a09-a010-4478-be98-6ba979bd44c9
   ```

2. Microsoft zeigt die verlangten Berechtigungen. **Akzeptieren** drücken.
3. Danach leitet Microsoft zum Broker zurück. Eine Fehlermeldung dort ist ohne Bedeutung, die Zustimmung ist gespeichert.

Statt der Adresse geht es auch im **Microsoft Entra Admin Center** der Schule, sobald die App dort eingetragen ist:
**Unternehmensanwendungen** → **LeTTo** → **Berechtigungen** → **Administratorzustimmung für &lt;Mandant&gt; erteilen**. Dort lässt sich die
Zustimmung auch wieder entziehen (App löschen oder deaktivieren). Dann ist die Anmeldung mit Microsoft für die ganze Schule gesperrt.

**Welche Rechte LeTTo verlangt:** nur `openid profile email`, also die Anmeldung selbst, den Namen und die E-Mail-Adresse des Benutzers. LeTTo
liest weder Mails noch Dateien, Kalender oder Gruppen der Schule und kann nichts im Mandanten ändern.

**Hinweise**

* Die App-ID `97254a09-a010-4478-be98-6ba979bd44c9` gehört zur App „LeTTo“ im Mandanten `lettogmbh.onmicrosoft.com` und ist für alle Schulen gleich,
  die den zentralen Broker nutzen. Sie ist kein Geheimnis, sie steht bei jeder Anmeldung in der Adresse.
* Microsoft zeigt die App als **„nicht überprüft“**, solange die Prüfung der LeTTo GmbH als Herausgeber bei Microsoft noch läuft. Danach steht
  dort „LeTTo GmbH“ mit Haken. Ob Benutzer dann selbst zustimmen dürfen, entscheidet weiter die Schule in ihren Einstellungen
  (Entra Admin Center → Unternehmensanwendungen → **Zustimmung und Berechtigungen**). Die einmalige Zustimmung durch den Administrator
  funktioniert in jedem Fall.
* Ohne die Zustimmung bleibt die Anmeldung mit LeTTo-Passwort und mit Google möglich, außer die
  [Passwort-Sperre](#passwort-login-sperren-und-freigeben) greift.
* Betreibt der Server keinen Broker, sondern hat eine **eigene Microsoft-App** im Mandanten der Schule
  ([Registrierungsdaten](../Registrierungsdaten/index.md)), ist die App schon im eigenen Mandanten. Die Zustimmung erteilt dann der Administrator,
  der die App registriert hat (in der App unter **API-Berechtigungen** → **Administratorzustimmung erteilen**).

### Zweiten Faktor eines Benutzers zurücksetzen

Der Administrator der Schule kann für **Benutzer seiner Schule**

* den **zweiten Faktor zurücksetzen**: Alle Faktoren des Benutzers (Authenticator-App, Wiederherstellungscodes, Passkeys) werden in Keycloak entfernt.
  Die Einstellung „zweiten Faktor verlangen“ bleibt unverändert, der Benutzer richtet ihn bei der nächsten Anmeldung wie beim ersten Mal neu ein.
  Bis dahin gilt er als „kein Faktor eingerichtet“, die Passwort-Sperre greift also nicht;
* alle **SSO-Verknüpfungen lösen**, z. B. wenn der Benutzer sein Google-Konto verloren hat. Er bestätigt dann beim nächsten SSO-Login wieder
  einmal mit seinem LeTTo-Passwort.

Beides geht in der **LeTTo-App** in der **Benutzerverwaltung** im **Admin-Modus** (roter Knopf **Admin** links in der Fußleiste): Benutzer suchen
und mit dem Bearbeiten-Symbol öffnen. Im Dialog des Benutzers steht
die Karte **Anmeldung mit SSO und zweiter Faktor** mit den Knöpfen für die gewünschte Aktion. Die Karte zeigt Verknüpfungen, ob der Benutzer den zweiten Faktor verlangt und eingerichtet hat und ob die Anmeldung nur mit Passwort gesperrt
oder freigegeben ist. Dahinter steht die Administrator-Schnittstelle des Login-Service (Token eines Administrators im Header `Authorization`):

| Aktion | Aufruf |
|---|---|
| Zustand eines Benutzers (Verknüpfungen, zweiter Faktor) | `GET /login/api/admin/sso_admin_info?username=…` |
| Alle Verknüpfungen lösen | `POST /login/api/admin/sso_admin_unlink` mit `{"username":"…"}` |
| Zweiten Faktor zurücksetzen | `POST /login/api/admin/sso_admin_mfa_reset` mit `{"username":"…"}` |
| Passwort-Login befristet freigeben bzw. widerrufen | `POST /login/api/admin/sso_admin_release` mit `{"username":"…","hours":4}` (1–24, 0 = widerrufen) |
| Protokoll der Freigaben der Schule (neueste 100) | `GET /login/api/admin/sso_admin_release_log` |

Benutzer und Lehrer ohne Administratorrecht bekommen auf diese Aufrufe **403**. Ein Administrator kann nur Benutzer der **eigenen Schule**
verwalten. Jede Aktion steht im Log des Login-Service.

## Passwort-Login sperren und freigeben

Solange die Anmeldung mit Passwort keinen zweiten Faktor kennt, könnte jemand mit dem Passwort den Faktor umgehen. Der Server-Administrator kann
deshalb im Setup-Service unter **Konfiguration → SSO-Anbieter → Allgemein** den Schalter **Passwort-Login mit zweitem Faktor sperren** einschalten
(`SSO_PASSWORD_LOCK=true`, ab Werk aus).

* **Wer gesperrt ist:** Benutzer, die den zweiten Faktor verlangen **und** sich schon mindestens einmal mit dem Faktor über SSO angemeldet haben.
  Wer den Faktor nur eingeschaltet, aber noch nicht eingerichtet hat, kann sich weiter mit Passwort anmelden.
* **Was gesperrt ist:** die Anmeldung mit LeTTo-Benutzername und Passwort auf allen Wegen (Login-Seite, App, LeTTo-Server, auch mit LDAP-Passwort).
  Die Anmeldung zeigt eine eigene Meldung und zählt nicht als Fehlversuch. Die Anmeldung über Google bzw. Microsoft mit Faktor bleibt möglich.
* **Freigabe:** Für einen Notfall kann die Anmeldung nur mit Passwort für **1 bis 24 Stunden** erlaubt werden:
  * der **Administrator der Schule** für alle Benutzer der Schule außer sich selbst (im Admin-Modus der Benutzerverwaltung; ohne Admin-Modus
    wie ein Lehrer nur für Schüler),
  * ein **Lehrer** für alle **Schüler** der Schule.

  Beide machen das in der **Benutzerverwaltung** der App: Benutzer suchen, mit dem Bearbeiten-Symbol öffnen, Karte **Anmeldung mit SSO und
  zweiter Faktor** (Lehrer sehen sie nur bei Schülern). Die Karte zeigt den Zustand („gesperrt“, „möglich“ oder „freigegeben bis … (von …)“). Dauer wählen und **Passwort-Login
  freigeben** drücken, mit **Freigabe widerrufen** endet sie sofort. Nach Ablauf gilt die Sperre wieder von selbst.
* **Protokoll:** Jede Freigabe und jeder Widerruf wird mit Zeitpunkt, Benutzer, Ende und wer sie erteilt hat (mit Rolle) gespeichert
  (Mongo, Sammlung `ssoreleaselog`) und im Log des Login-Service vermerkt. Der Administrator sieht das Protokoll seiner Schule in der App mit dem Knopf
  **Protokoll der Freigaben** in der Benutzerverwaltung (im Admin-Modus neben **Neuer Benutzer**).

Die Schnittstelle für Lehrer (Token eines Lehrers im Header `Authorization`):

| Aktion | Aufruf |
|---|---|
| Zustand eines Schülers (ohne Verknüpfungen) | `GET /login/api/teacher/sso_teacher_info?username=…` (403, wenn es kein Schüler der Schule ist) |
| Passwort-Login befristet freigeben bzw. widerrufen | `POST /login/api/teacher/sso_teacher_release` mit `{"username":"…","hours":2}` (1–24, 0 = widerrufen) |

Abgewiesene Aufrufe liefern `ok: false` mit einer Meldung: `sso.error.hours` (Dauer nicht 1–24), `sso.error.notstudent` (Lehrer und kein Schüler),
`sso.error.self` (eigene Anmeldung), `sso.error.notfound` (Benutzer unbekannt), `sso.error.disabled` (SSO oder zweiter Faktor aus).

> **Hinweis:** Wer einen Schüler freigibt, sollte sich vorher vergewissern, dass er wirklich mit dem Schüler spricht (z. B. im Unterricht).
> Eine Bestätigung durch die App ist noch nicht vorgesehen.

### Notfall: Zurücksetzen in Keycloak

Ist der Login-Service nicht verfügbar, kann der Server-Administrator den Faktor in der Keycloak-Konsole entfernen
(`http://127.0.0.1:8480/auth`, nur am Server erreichbar, siehe [Erreichbarkeit und Sicherheit](../index.md)):
Realm `letto` → Users → Benutzer wählen → Credentials → den Eintrag „OTP“ löschen.

## Wie es funktioniert

* In Keycloak gibt es den Ablauf **`letto-postbroker`**. Er läuft nach der Anmeldung beim externen Anbieter und kennt zwei Stufen:
  Stufe 1 gilt mit dem Anbieter-Login, Stufe 2 verlangt zusätzlich den Code und richtet ihn beim ersten Mal ein.
  Das Setup-Service legt den Ablauf an und trägt ihn bei jedem Anbieter ein (Setup → Konfiguration → SSO-Anbieter → Speichern). Auf einer
  bestehenden Installation also einmal **Speichern** drücken.
* Verlangt ein Benutzer den zweiten Faktor, fordert der Login-Service nach der Anmeldung beim Anbieter bei Keycloak die Stufe 2 an
  (`acr_values=mfa`). Er prüft **selbst** am ID-Token, dass die Stufe erreicht wurde und dass es dasselbe Konto ist. Ein Token ohne
  Stufe 2 wird abgewiesen. Der Login-Service verlässt sich dabei nicht darauf, dass Keycloak den Code abgefragt hat.
* Ohne die Einstellung „zweiten Faktor verlangen“ kommt kein Code. Ein Konto ohne lokales Passwort kann nie „nur mit Code“ anmelden,
  weil der Anbieter-Login immer vorausgeht.
* Meldet sich ein Benutzer über SSO mit bestätigter Stufe 2 an, vermerkt der Login-Service das bei ihm („Faktor eingerichtet“). Danach greift die
  Passwort-Sperre ohne Rückfrage bei Keycloak, sie wirkt also auch, wenn Keycloak gerade nicht läuft. Das Zurücksetzen des Faktors löscht den Vermerk.
* **MFA bei Microsoft:** Microsoft weist eine erfolgte MFA im Claim `amr` aus (optionaler Anspruch der App des Brokers). Der Broker gibt den
  Nachweis als Claim `upstream_amr` = `mfa` an den Keycloak des Servers weiter, dort gilt er nur für die eine Sitzung (Sitzungsnotiz). Der
  Login-Service wertet ihn als Stufe 2, wenn `SSO_UPSTREAM_MFA` ein ist. Die Mapper legt das Setup-Service beim Speichern der SSO-Anbieter an.
* Die Einstellung je Benutzer (Faktor verlangt, Faktor eingerichtet, Freigabe) liegt im Login-Service (Mongo, Sammlung `ssousersettings`), die Faktoren selbst in Keycloak.
  Sie sind im MySQL-Backup (Datenbank `keycloak`) enthalten.

## Hinweise und Grenzen

* **Erste Einrichtung:** Solange noch kein Faktor eingerichtet ist, kann jeder mit Zugang zum Konto beim Anbieter den ersten Faktor einrichten
  (der erste Benutzer gewinnt). Der Schutz beginnt also, sobald das Konto seinen Faktor hat. Lehrer und Administratoren sollten ihn deshalb gleich
  bei der Einführung einrichten.
* **Wiederherstellungscodes** und **Passkeys** sind in Keycloak vorhanden, aber noch nicht eingerichtet und nicht erprobt.
* Der Code wird bei jeder Anforderung der Stufe 2 neu verlangt. Im Alltag ist das jeder SSO-Login eines Benutzers mit eingeschaltetem zweiten Faktor.
* Ohne den Schalter oder bei ausgeschaltetem SSO ändert sich nichts an der bisherigen Anmeldung.

## Rücksprungadressen (für die App)

Beim Verknüpfen im Profil leitet der Login-Service nach der Anmeldung beim Anbieter zu einer Adresse zurück, die die Anwendung mitgibt.
Erlaubt sind Adressen auf dem Server der Installation. Weitere (z. B. das Adressschema der nativen App) trägt der Server-Administrator in der `.env`
ein: `SSO_RETURN_PREFIXES`, mehrere Präfixe mit Komma getrennt (ein Schema mit `://`, eine Adresse mit `/` am Ende). Alles andere wird abgelehnt,
damit der Login-Service nicht als offene Weiterleitung missbraucht werden kann.

## siehe auch

* [Keycloak (SSO)](../index.md): Installation, Anmeldung über SSO, Variablen
* [Registrierungsdaten für Google und Microsoft besorgen](../Registrierungsdaten/index.md)
