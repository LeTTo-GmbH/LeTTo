# Zweiter Faktor (2FA)

Ein **zweiter Faktor** schützt den LeTTo-Zugang auch dann, wenn jemand das Passwort oder das Google- bzw. Microsoft-Konto kennt. Nach der
Anmeldung bestätigt der Benutzer zusätzlich mit etwas, das nur er hat:

| Faktor | Wie |
|---|---|
| **Authenticator-App** | App am Handy (z. B. Microsoft Authenticator, Google Authenticator, FreeOTP), zeigt alle 30 Sekunden einen neuen sechsstelligen Code |
| **Passkey** | Bestätigung mit Fingerabdruck, Gesichtserkennung oder PIN, z. B. Windows Hello, Handy oder Sicherheitsschlüssel |
| **Wiederherstellungscodes** | Liste von Einmal-Codes für den Notfall, wenn Handy oder Passkey nicht zur Hand sind |

Der zweite Faktor gilt für **alle Anmeldearten**: mit LeTTo-Passwort auf der Login-Seite, mit Google und mit Microsoft. Er gehört zum
LeTTo-Benutzer, nicht zu einem einzelnen Konto beim Anbieter.

> **Stand:** Version 1.3. Umgesetzt sind die drei Faktoren, die Selbstverwaltung auf der Seite „Zweiter Faktor“, der zweite Faktor bei der
> Anmeldung mit Passwort und über SSO, das Zurücksetzen durch Schuladmin, Lehrer (für Schüler) und globalen Administrator sowie die befristete
> Freigabe der Anmeldung nur mit Passwort, auch in der LeTTo-App, und die [Pflicht zum zweiten Faktor je Rolle](#pflicht-je-rolle) mit
> Ausnahmen für einzelne Benutzer. Welche Faktorarten erlaubt sind, regeln Server und Schule je Rolle: [Anmeldearten je Rolle](../Anmeldearten/index.md). Noch nicht umgesetzt: Benachrichtigungen per E-Mail.

> **Zentraler Schalter:** Der zweite Faktor braucht [Keycloak](../index.md) auf dem Server. Der Administrator des Servers schaltet ihn (und SSO
> insgesamt) im Setup-Service für alle Benutzer aus und ein (Konfiguration → SSO-Anbieter → Allgemein). Ist er aus, gibt es in Profil und App
> keine Einstellung dazu und es wird kein Faktor verlangt.

## Für Benutzer

### Zweiten Faktor einschalten

1. Im **Profil** die Karte **Anmeldung mit Google oder Microsoft (SSO)** öffnen (LeTTo-App: Profil; bisheriges Main: Schlüssel-Symbol in der
   Werkzeugleiste, Seite „Anmeldung und Sicherheit“).
2. **Bei der Anmeldung zusätzlich einen zweiten Faktor verlangen** einschalten. Ein verknüpftes Google- oder Microsoft-Konto ist dafür nicht nötig.
3. Bei der **nächsten Anmeldung** führt LeTTo nach dem Passwort (bzw. nach Google oder Microsoft) zur Einrichtung der Authenticator-App:
   * App am Handy öffnen und den **QR-Code** scannen (oder den angezeigten Schlüssel eintippen),
   * den **Code aus der App** eingeben,
   * bei **Name des Geräts mit der App** einen Namen für das Handy vergeben (z. B. „Handy privat“). Gemeint ist das Handy mit der App, nicht
     der Rechner, an dem man sich gerade anmeldet.
4. Ab dann fragt jede Anmeldung nach dem Faktor. Der Code wechselt alle 30 Sekunden und gilt nur einmal.

Danach lassen sich auf der Seite **Zweiter Faktor** weitere Faktoren hinzufügen, vor allem **Wiederherstellungscodes** für den Notfall.

Der Schalter ist **eingeschaltet und gesperrt**, wenn
* die Schule (oder der Server) den Faktor für deine Rolle verlangt, siehe [Pflicht je Rolle](#pflicht-je-rolle). Darunter steht dann „Für deine
  Rolle verlangt die Schule den zweiten Faktor.“ Hast du noch keinen Faktor, richtest du ihn bei der nächsten Anmeldung ein.
* du schon einen Faktor eingerichtet hast. Ein eingerichteter Faktor wird immer verlangt. Zum Ausschalten zuerst alle Faktoren auf der Seite
  **Zweiter Faktor** entfernen (unter einer Pflicht der Rolle lässt sich der letzte Faktor nicht entfernen).

### Anmelden mit zweitem Faktor

* **Mit Passwort auf der Login-Seite:** Benutzername und Passwort wie gewohnt. Danach leitet LeTTo auf die Anmeldeseite von Keycloak (im
  LeTTo-Design) und fragt den Faktor ab. Das Passwort selbst bleibt beim Login-Service, Keycloak bekommt es nie zu sehen.
* **Mit Google oder Microsoft:** nach der Anmeldung beim Anbieter dieselbe Abfrage.
* Keycloak zeigt den Faktor, mit dem man zuletzt angemeldet war. Mit **Anderen Faktor verwenden** wählt man einen anderen (App, Passkey,
  Wiederherstellungscode).
* Die Seiten von Keycloak gibt es auf Deutsch, Englisch, Französisch und Spanisch. Die Sprache kommt aus dem Browser und lässt sich rechts oben
  umstellen.
* Über dem Codefeld steht der Benutzer mit Schule, z. B. „max (htlstp)“. Mit dem Pfeil daneben beginnt die Anmeldung neu.

Bei **Microsoft** kann die mehrstufige Anmeldung von Microsoft den LeTTo-Faktor ersetzen, siehe [unten](#mehrstufige-anmeldung-bei-microsoft).

### Faktoren verwalten (Seite „Zweiter Faktor“)

Im Profil in der SSO-Karte **Faktoren verwalten** drücken. LeTTo verlangt zuerst den vorhandenen Faktor und öffnet dann die Seite
**Zweiter Faktor** mit drei Reitern:

| Reiter | Was es gibt |
|---|---|
| **Authenticator-Apps** | Liste mit Name und Datum, **Authenticator-App hinzufügen**, **Löschen** |
| **Passkeys** | Liste mit Name und Datum, **Passkey hinzufügen**, **Löschen** |
| **Wiederherstellung** | Anzahl der übrigen Codes, **Wiederherstellungscodes erzeugen** bzw. **Neue Codes erzeugen (alte werden ungültig)** |

* Es können **mehrere** Apps und Passkeys eingerichtet sein, z. B. Handy und Tablet oder Windows Hello an zwei Rechnern. Jeder davon reicht für
  die Anmeldung.
* **Passkey:** Der Browser bzw. Windows fragt nach Fingerabdruck, Gesicht oder PIN. Ein Passkey gilt nur für diesen LeTTo-Server, auch wenn
  er mehrere Schulen hat. Er ersetzt das Passwort nicht, er ist nur der zweite Faktor.
* **Wiederherstellungscodes:** Keycloak erzeugt 12 Codes und zeigt sie **nur einmal** an: ausdrucken, herunterladen oder an einem sicheren Ort
  speichern. Jeder Code gilt einmal. Neue Codes machen die alten ungültig.
* **Absicherung:** Beim Hinzufügen verlangt Keycloak einen schon vorhandenen Faktor. Löschen geht nur bis 5 Minuten nach der Bestätigung mit dem
  zweiten Faktor, sonst zeigt die Seite **Zweiten Faktor bestätigen**. So kann niemand mit einem fremden Passwort oder einer offenen Sitzung
  eigene Faktoren einschleusen oder die vorhandenen entfernen.
* Wird der **letzte** Faktor gelöscht, richtet man bei der nächsten Anmeldung wieder eine App ein, solange „zweiten Faktor verlangen“
  eingeschaltet ist.
* **Zurück zu LeTTo** bzw. **Fertig** führt zurück. Die Seite gilt nur kurz. Ist sie abgelaufen, im Profil erneut **Faktoren verwalten** drücken.

**Ausschalten:** Im Profil **Bei der Anmeldung zusätzlich einen zweiten Faktor verlangen** abschalten. Die eingerichteten Faktoren bleiben
gespeichert, werden aber nicht mehr verlangt. Beim erneuten Einschalten müssen sie nicht neu eingerichtet werden. Nicht mehr benötigte Faktoren
löscht man auf der Seite „Zweiter Faktor“.

### Google- und Microsoft-Konto gemeinsam

Wer schon einen Faktor hat und ein weiteres Konto verknüpft (z. B. Microsoft zusätzlich zu Google), meldet sich danach mit beiden Konten und mit
dem Passwort mit **denselben** Faktoren an. Der Login-Service führt die Konten dafür im Keycloak des Servers zusammen. Getrennt bleiben ein
hinzukommendes Konto, das schon eigene Faktoren hat (die gingen sonst verloren), und zwei Konten desselben Anbieters (z. B. zwei Google-Konten).

Auch die erste Anmeldung mit einem neuen SSO-Konto, bei der man sich einmal mit dem LeTTo-Passwort ausweist, verlangt danach den Faktor.

### Mehrstufige Anmeldung bei Microsoft

Viele Schulen verlangen bei Microsoft selbst schon eine mehrstufige Anmeldung (MFA, z. B. mit der Microsoft Authenticator-App). Wer sich so
angemeldet hat, wird von LeTTo nicht noch einmal nach dem Faktor gefragt. Ob Microsoft eine MFA verlangt, stellt der Microsoft-Administrator der
Schule ein, nicht LeTTo. Ohne MFA bei Microsoft fragt LeTTo wie gewohnt den eigenen Faktor ab.

Das gilt nur bei der Anmeldung über den [zentralen SSO-Broker](../Zentraler-Broker/index.md): Er reicht den Nachweis von Microsoft an den Server
weiter. Der globale Administrator kann es im Setup-Service abschalten (Konfiguration → SSO-Anbieter, „Microsoft-MFA als zweiten Faktor
anrechnen“, `SSO_UPSTREAM_MFA`). Dann verlangt LeTTo nach jeder Microsoft-Anmeldung den eigenen Faktor.

### Handy verloren oder Code geht nicht

* **Wiederherstellungscode verwenden:** bei der Anmeldung **Anderen Faktor verwenden** → **Wiederherstellungscode**. Danach auf der Seite
  „Zweiter Faktor“ die verlorene App löschen und eine neue einrichten.
* **Anderen Faktor verwenden**, wenn noch ein Passkey oder eine zweite App eingerichtet ist.
* Ohne jeden Faktor hilft der **Administrator der Schule**, bei Schülern auch ein **Lehrer**: Er setzt den Faktor zurück oder gibt die
  Anmeldung nur mit Passwort für einige Stunden frei (siehe [unten](#für-schuladmins-und-lehrer)). Dazu muss man persönlich vorbeikommen und
  sich ausweisen.
* Wird der Code abgelehnt: Uhrzeit des Handys prüfen (automatische Zeit einschalten) und auf den nächsten Code warten.

### LeTTo-App und Moodle

* **LeTTo-App:** Die Anmeldung läuft wie auf der Login-Seite. Nach Benutzername und Passwort öffnet die App die Seite für den Faktor im
  Browser (beim ersten Mal die Einrichtung der Authenticator-App), danach ist man in der App angemeldet. Die Anmeldung mit Google bzw.
  Microsoft geht wie bisher.
* **Moodle und andere LMS (LTI):** Der Einstieg aus dem LMS zählt als Anmeldung durch das LMS. LeTTo fragt dort keinen Faktor ab.

## Für Schuladmins und Lehrer

### Pflicht je Rolle

Der Schuladmin legt fest, welche Rollen der Schule den zweiten Faktor **verwenden müssen**: in der **LeTTo-App**, **Benutzerverwaltung** im
Admin-Modus, Knopf **Pflicht zum zweiten Faktor**. Zur Wahl stehen **Schüler**, **Lehrer** und **Administratoren**.

* Rollen, die der Server vorgibt ([Mindestpflicht des Servers](#mindestpflicht-des-servers)), sind fest angehakt und mit **vom Server vorgegeben**
  markiert. Die Schule kann Rollen nur dazunehmen, nicht abwählen.
* Hat ein Benutzer mehrere Rollen, genügt eine mit Pflicht.
* Wer unter die Pflicht fällt und noch keinen Faktor hat, richtet bei der nächsten Anmeldung die Authenticator-App ein (wie beim
  [Einschalten](#zweiten-faktor-einschalten)). Den eigenen Schalter im Profil kann er nicht mehr ausschalten, den letzten Faktor nicht selbst
  entfernen. Zurücksetzen durch Schuladmin oder Lehrer geht weiterhin, danach wird wieder eingerichtet.
* Die Pflicht gilt für alle Anmeldearten: Passwort auf der Login-Seite, LeTTo-App, Google und Microsoft.
* Ohne Pflicht bleibt es wie bisher: Jeder entscheidet im Profil selbst.

### Ausnahme für einzelne Benutzer

Einzelne Benutzer nimmt der Schuladmin von der Pflicht ihrer Rolle aus: Benutzer in der Benutzerverwaltung (Admin-Modus) öffnen, in der Karte
**Anmeldung mit SSO und zweiter Faktor** auf **Von der Pflicht ausnehmen** drücken und bestätigen. Die Karte zeigt dann
„Pflicht der Rolle: ja · ausgenommen von …“. **Ausnahme aufheben** stellt die Pflicht wieder her.

* Die Ausnahme ist dauerhaft (für einen kurzen Notfall gibt es die [befristete Freigabe](#passwort-login-befristet-freigeben)).
* Hat der Benutzer selbst einen Faktor eingerichtet oder den Faktor im Profil eingeschaltet, wird er trotz Ausnahme verlangt.
* Sich selbst kann niemand ausnehmen.

### Faktoren eines Benutzers zurücksetzen

In der **LeTTo-App** in der **Benutzerverwaltung** den Benutzer suchen und mit dem Bearbeiten-Symbol öffnen. Die Karte **Anmeldung mit SSO und
zweiter Faktor** zeigt verknüpfte Konten, ob der Faktor verlangt wird, die eingerichteten **Zweiten Faktoren** (Art, Name, Datum, übrige
Wiederherstellungscodes) und den Zustand der Anmeldung nur mit Passwort.

* **Zurücksetzen** neben einem Faktor entfernt nur diesen, z. B. die App am verlorenen Handy. **Alle Faktoren zurücksetzen** entfernt alle.
* Vorher muss das Häkchen **Die Person ist anwesend und hat sich ausgewiesen** gesetzt sein. Ohne Häkchen wird nichts zurückgesetzt.
* Bleibt „zweiten Faktor verlangen“ eingeschaltet, richtet der Benutzer bei der nächsten Anmeldung wieder eine App ein.

Wer darf was:

| Rolle | Darf |
|---|---|
| **Schuladmin** (im Admin-Modus, roter Knopf **Admin** in der Fußleiste) | alle Benutzer der eigenen Schule: Faktoren zurücksetzen, **Alle Verknüpfungen lösen**, Passwort-Login freigeben, Pflicht je Rolle festlegen, Benutzer ausnehmen, Protokoll lesen |
| **Lehrer** | nur **Schüler** der eigenen Schule: Faktoren zurücksetzen, Passwort-Login freigeben |
| **globaler Administrator** | im [Setup-Service](#für-den-administrator-des-servers) für alle Schulen des Servers, auch Pflicht je Rolle und Ausnahmen |

Niemand kann seine eigenen Faktoren auf diesem Weg zurücksetzen. Die eigenen verwaltet jeder auf der Seite „Zweiter Faktor“.

### Passwort-Login befristet freigeben

Für einen Notfall (Handy vergessen, Test beginnt gleich) kann die Anmeldung **nur mit Passwort** für **1 bis 24 Stunden** erlaubt werden, ohne
die Faktoren zu löschen: in derselben Karte Dauer wählen, Häkchen setzen und **Passwort-Login freigeben** drücken. Die Freigabe gilt auf der
Login-Seite und in der App. **Freigabe widerrufen** beendet sie sofort (ohne Häkchen). Nach Ablauf gilt wieder der Faktor.

### Protokoll

Im selben Protokoll steht auch das Aufheben einer [Wartezeit nach Fehlversuchen](../../../../Konfiguration/Passwort-Richtlinie/index.md#wartezeit-aufheben).

Jede Freigabe, jeder Widerruf, jedes Zurücksetzen, jede Änderung der Pflicht je Rolle und jede Ausnahme wird gespeichert: Zeitpunkt, Benutzer,
wer es getan hat (mit Rolle), bei Faktoren Art und Name, bei der Pflicht die Rollen, und ob die Anwesenheit bestätigt wurde. Der Schuladmin
sieht das Protokoll in der Benutzerverwaltung im Admin-Modus mit dem Knopf **Protokoll (Freigaben, Reset, Pflicht)**. Zusätzlich steht jede
Aktion im Log des Login-Service.

> **Hinweis:** Wer einen Faktor zurücksetzt oder freigibt, sollte sich vergewissern, dass er wirklich mit dem Benutzer spricht, z. B. im
> Unterricht oder mit Ausweis. Das Häkchen ist diese Bestätigung und steht im Protokoll.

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
* Ohne die Zustimmung bleibt die Anmeldung mit LeTTo-Passwort auf der Login-Seite (gegebenenfalls mit zweitem Faktor) und mit Google möglich.
* Betreibt der Server keinen Broker, sondern hat eine **eigene Microsoft-App** im Mandanten der Schule
  ([Registrierungsdaten](../Registrierungsdaten/index.md)), ist die App schon im eigenen Mandanten. Die Zustimmung erteilt dann der Administrator,
  der die App registriert hat (in der App unter **API-Berechtigungen** → **Administratorzustimmung erteilen**).

## Für den Administrator des Servers

### Faktoren im Setup-Service zurücksetzen

Der globale Administrator öffnet im Setup-Service das **Cockpit** der Schule, Reiter **Benutzer**, und drückt beim Benutzer **2FA**. Die Karte
**Zweite Faktoren von …** zeigt Verknüpfungen, ob der Faktor verlangt wird, ob der Passwort-Login gesperrt ist und die Faktoren mit Art, Name
und Datum. Zurücksetzen geht einzeln oder für alle, auch hier nur mit dem Häkchen **Die Person ist anwesend und hat sich ausgewiesen**. Die
Aktion steht im Protokoll der Schule mit der Rolle `global`.

### Mindestpflicht des Servers

Unter **Konfiguration → SSO-Anbieter → Allgemein**, Zeile **Zweiter Faktor Pflicht für**, wählt der Administrator des Servers Rollen, die an
**allen Schulen** den zweiten Faktor verwenden müssen (`.env` `SSO_MFA_ROLES`, z. B. `teacher,admin`, ab Werk leer). Die Schulen können
weitere Rollen dazunehmen, aber diese nicht abwählen. Der Login-Service liest den Wert beim Start (`sso_mfa_roles` in
`docker-service-login.yml`): Stammt die Datei aus einer älteren Version, unter **Konfiguration → Update-Konfiguration** bzw. auf der Seite des
Login-Service mit **yml aktualisieren** neu erzeugen. Speichern der SSO-Seite startet den Login-Service neu.

### Pflicht und Ausnahmen im Schul-Cockpit

Im **Cockpit** der Schule, Reiter **Benutzer**, zeigt die Karte **Zweiter Faktor: Pflicht je Rolle** die Rollen mit Pflicht: die des Servers
fest angehakt (Markierung **Server**), die der Schule zum Ändern. Die Karte **Zweite Faktoren von …** (Knopf **2FA** beim Benutzer) zeigt
zusätzlich „Pflicht der Rolle“ und eine Ausnahme mit dem, der sie gesetzt hat, und hat die Knöpfe **Von der Pflicht ausnehmen** bzw.
**Ausnahme aufheben**. Änderungen stehen im Protokoll der Schule mit der Rolle `global`.

### Einrichtung

* Das Setup-Service richtet alles in Keycloak ein, wenn Keycloak installiert wird und wenn die SSO-Seite gespeichert wird
  (Konfiguration → SSO-Anbieter → **Speichern**): den Ablauf mit den drei Faktoren, die Passkey-Einstellungen, den versteckten Anbieter
  „LeTTo-Login“ für die Anmeldung mit Passwort, die Sprachen und die LeTTo-Texte der Keycloak-Seiten. Nach einem Update also einmal
  **Speichern** drücken.
* **LeTTo-Design der Keycloak-Seiten** (Theme `letto`, hell und dunkel nach Einstellung des Browsers): Das Setup-Service legt es bei der
  Installation von Keycloak und bei jedem Start unter `/opt/letto/docker/keycloak/themes/letto` ab. Hat es sich geändert, startet das
  Setup Keycloak neu. Keycloak bindet den Ordner über `docker-service-keycloak.yml` ein. Stammt die Datei aus einer älteren Version,
  unter **Konfiguration → Update-Konfiguration** neu erzeugen. Kennt Keycloak das Theme nicht, bleiben die Standardseiten von
  Keycloak, die Anmeldung funktioniert trotzdem. Ein anderes Theme, das ein Administrator in Keycloak eingestellt hat, bleibt unverändert.
* Für die Anmeldung mit Passwort braucht der Login-Service das Geheimnis `SSO_LETTO_LOGIN_SECRET`. Das Setup legt es beim Speichern der SSO-Seite
  in der `.env` an, wenn es fehlt. Stammt die Datei `docker-service-login.yml` aus einer älteren Version, unter **Konfiguration →
  Update-Konfiguration** neu erzeugen.
* **Hostname nicht mehr ändern:** Passkeys sind an den Hostnamen von Keycloak gebunden (`KEYCLOAK_PUBLIC_URL`, z. B.
  `https://server.schule.at/auth`), auch bei Schulen mit [eigener Domain](../../../Schul-Domain/index.md). Nach einem Wechsel müssen alle
  Benutzer ihre Passkeys neu einrichten.

### Passwort-Login in App und API sperren

Auf der **Login-Seite** und in der **LeTTo-App** führt die Anmeldung mit Passwort immer über den Faktor, wenn der Benutzer ihn verlangt. Andere
Wege mit Passwort (z. B. die Anmeldung am LeTTo-Server und ältere Schnittstellen) kennen den Faktor nicht. Der Schalter
**Passwort-Login mit zweitem Faktor sperren** (Konfiguration → SSO-Anbieter → Allgemein, `SSO_PASSWORD_LOCK=true`, ab Werk aus) sperrt diese
Anmeldung für Benutzer mit Faktor:

* **Wer gesperrt ist:** Benutzer, die einen Faktor eingerichtet **und** sich schon mindestens einmal damit angemeldet haben (ein eingerichteter
  Faktor wird immer verlangt).
* **Was gesperrt ist:** die Anmeldung mit Benutzername und Passwort ohne Faktor über App, Schnittstelle und LeTTo-Server (auch mit
  LDAP-Passwort). Sie zeigt eine eigene Meldung und zählt nicht als Fehlversuch.
* Eine [befristete Freigabe](#passwort-login-befristet-freigeben) hebt die Sperre für die gewählte Dauer auf.

### Notfall: Zurücksetzen in Keycloak

Ist der Login-Service nicht verfügbar, kann der Server-Administrator Faktoren in der Keycloak-Konsole entfernen
(`http://127.0.0.1:8480/auth`, nur am Server erreichbar, siehe [Erreichbarkeit und Sicherheit](../index.md)):
Realm `letto` → Users → Benutzer `letto.<schule>.<benutzer>` → Credentials → Eintrag löschen.

## Schnittstelle

Alle Aufrufe mit dem LeTTo-Token im Header `Authorization`. Aktionen an anderen Benutzern brauchen `"present": true`.

| Aktion | Aufruf |
|---|---|
| Eigener Zustand | `GET /login/api/student/sso_info` |
| Faktor verlangen bzw. nicht mehr verlangen | `POST /login/api/student/sso_mfa` mit `{"enabled":true}` |
| Seite „Zweiter Faktor“ öffnen (einmalige Adresse) | `POST /login/api/student/sso_factors_start` |
| Zustand eines Benutzers (Schuladmin) | `GET /login/api/admin/sso_admin_info?username=…` |
| Faktoren zurücksetzen (Schuladmin) | `POST /login/api/admin/sso_admin_mfa_reset` mit `{"username":"…","present":true}`, einzeln mit `"factorId":"…"` |
| Alle Verknüpfungen lösen (Schuladmin) | `POST /login/api/admin/sso_admin_unlink` mit `{"username":"…"}` |
| Passwort-Login freigeben bzw. widerrufen (Schuladmin) | `POST /login/api/admin/sso_admin_release` mit `{"username":"…","hours":4,"present":true}` (1–24, 0 = widerrufen) |
| Protokoll der Schule (neueste 100) | `GET /login/api/admin/sso_admin_release_log` |
| Zustand eines Schülers (Lehrer) | `GET /login/api/teacher/sso_teacher_info?username=…` |
| Faktoren eines Schülers zurücksetzen (Lehrer) | `POST /login/api/teacher/sso_teacher_mfa_reset` wie beim Schuladmin |
| Passwort-Login eines Schülers freigeben (Lehrer) | `POST /login/api/teacher/sso_teacher_release` wie beim Schuladmin |
| Pflicht je Rolle lesen bzw. speichern (Schuladmin) | `GET /login/api/admin/sso_admin_policy`, `POST` mit `{"roles":["student","teacher"]}` (`student`, `teacher`, `admin`; Rollen des Servers werden ignoriert) |
| Benutzer ausnehmen bzw. Ausnahme aufheben (Schuladmin) | `POST /login/api/admin/sso_admin_exempt` mit `{"username":"…","enabled":true}` |
| Pflicht je Rolle bzw. Ausnahme (globaler Administrator) | `GET /login/api/global/sso_global_policy?school=…`, `POST` mit `{"school":"…","roles":[…]}`, `POST /login/api/global/sso_global_exempt` mit `{"school":"…","username":"…","enabled":true}` |
| Zustand bzw. Zurücksetzen (globaler Administrator) | `GET /login/api/global/sso_global_info?school=…&username=…`, `POST /login/api/global/sso_global_mfa_reset` mit zusätzlich `"school":"…"` |

**Anmeldung mit Passwort** (`POST /login/api/open/jwtlettologin`, wie die App): Verlangt der Benutzer den Faktor und hat er keine Freigabe,
kommt bei richtigem Passwort kein Token, sondern `"message": "second factor via keycloak"` mit `redirectUri`. Diese Adresse öffnet der Client im
Browser (einmalig, 2 Minuten gültig, ohne Passwort). Danach geht es wie bei der Anmeldung über SSO weiter.

Abgewiesene Aufrufe liefern `ok: false` mit einer Meldung, z. B. `sso.error.hours` (Dauer nicht 1–24), `sso.error.notstudent` (Lehrer und kein
Schüler), `sso.error.self` (eigener Zugang), `sso.error.notfound` (Benutzer oder Faktor unbekannt), `sso.error.disabled` (SSO oder Faktor aus),
`sso.error.mfa.policy` bzw. `sso.error.mfa.factor` (eigenen Faktor unter Pflicht bzw. mit eingerichtetem Faktor abschalten).
`sso_info` liefert zusätzlich `mfaPolicy` (Pflicht der Rolle), `mfaExempt` und `mfaExemptBy`.
Benutzer ohne die nötige Rolle bekommen **403**.

## Wie es funktioniert

* **Faktoren in Keycloak:** App, Passkeys und Wiederherstellungscodes liegen im Keycloak des Servers (Realm `letto`, Datenbank `keycloak` im
  MySQL-Backup). LeTTo speichert keine Geheimnisse davon. Ein LeTTo-Benutzer hat dort ein Konto `letto.<schule>.<benutzer>`, mit dem seine
  Google-, Microsoft- und Passwort-Anmeldung verknüpft sind.
* **Ablauf:** Die Abläufe `letto-browser` und `letto-postbroker` haben eine Stufe 2. Hat der Benutzer Faktoren, bietet sie App, Passkey und
  Wiederherstellungscode zur Wahl an. Hat er keine, richtet sie die App ein.
* **Anmeldung mit Passwort (Anbieter „LeTTo-Login“):** Der Login-Service prüft das Passwort selbst (mit LDAP und Fehlversuchsschutz). Wird ein
  Faktor verlangt, stellt er statt des LeTTo-Tokens ein einmaliges Ticket aus (2 Minuten, an ein Cookie gebunden) und schickt den Browser zu
  Keycloak. Keycloak meldet den Benutzer beim versteckten Anbieter „LeTTo-Login“ an. Das ist der Login-Service selbst als OpenID-Anbieter unter
  `/login/open/oidc` (Spring Authorization Server, eigener Schlüssel in der Mongo-Sammlung `oidckey`). Danach fragt Keycloak den Faktor ab.
* **Prüfung im Login-Service:** Nach jeder Anmeldung mit Faktor prüft der Login-Service selbst am ID-Token, dass Stufe 2 erreicht wurde
  (`acr`) und dass es dasselbe Konto ist. Ein Token ohne Stufe 2 wird abgewiesen.
* **Einstellungen je Benutzer** (Faktor verlangt, Faktor eingerichtet, Freigabe) liegen in der Mongo des Login-Service (`ssousersettings`),
  das Protokoll in `ssoreleaselog`.
* **MFA bei Microsoft:** Microsoft weist eine MFA im Claim `amr` aus. Der Broker gibt ihn als `upstream_amr` = `mfa` an den Keycloak des Servers
  weiter, dort gilt er nur für die eine Sitzung. Der Login-Service wertet ihn als Stufe 2, wenn `SSO_UPSTREAM_MFA` ein ist.

## Rücksprungadressen (für die App)

Beim Verknüpfen und beim Öffnen der Seite „Zweiter Faktor“ leitet der Login-Service danach zu einer Adresse zurück, die die Anwendung mitgibt.
Erlaubt sind Adressen auf dem Server der Installation. Weitere (z. B. das Adressschema der nativen App) trägt der Server-Administrator in der
`.env` ein: `SSO_RETURN_PREFIXES`, mehrere Präfixe mit Komma getrennt (ein Schema mit `://`, eine Adresse mit `/` am Ende). Alles andere wird
abgelehnt, damit der Login-Service nicht als offene Weiterleitung missbraucht werden kann.

## siehe auch

* [Keycloak (SSO)](../index.md): Installation, Anmeldung über SSO, Variablen
* [Anmeldearten je Rolle](../Anmeldearten/index.md): erlaubte Anbieter, Passwort und Faktorarten je Rolle
* [Zentraler SSO-Broker](../Zentraler-Broker/index.md)
* [Registrierungsdaten für Google und Microsoft besorgen](../Registrierungsdaten/index.md)
