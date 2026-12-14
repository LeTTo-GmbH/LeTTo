# Veröffentlichen

Der Weg zu einem freigegebenen Plugin im Katalog besteht aus fünf Schritten.

## 1. Konto

1. Das LeTTo-Team lädt dich mit Name, E-Mail-Adresse und einer **Kennung** ein (Anfrage an office@letto.at). Die Kennung besteht aus `a-z`, `0-9` und `-` (3 bis 30 Zeichen, beginnt mit einem Buchstaben). Sie ist dein Namensraum `registry.letto.at/plugins/<kennung>/`.
2. Öffne [plugin.letto.at](https://plugin.letto.at/) und klicke auf **Anmelden** und dann auf **Entwickler-Anmeldung**. Du kommst zur Anmeldeseite des LeTTo-Logins (sso.letto.at). Wähle dort **Registrieren** und lege ein Konto mit **derselben E-Mail-Adresse** an, an die die Einladung ging. Das Passwort muss mindestens 12 Zeichen haben. Bestätige die Adresse über die zugeschickte Mail.
3. Danach meldest du dich auf demselben Weg (**Anmelden** → **Entwickler-Anmeldung**) mit diesem Konto an. Ohne Einladung, mit unbestätigter Adresse oder bei gesperrtem Konto meldet das Portal einen Fehler und gibt nichts frei. Passwort und E-Mail-Adresse des Kontos verwaltest du unter [Konto im LeTTo-Login](https://sso.letto.at/auth/realms/letto-dev/account).
4. Bei der ersten Anmeldung zeigt das Portal die [Nutzungsbedingungen](https://plugin.letto.at/pluginserver/nutzungsbedingungen) für Entwickler (mit Haftungsausschluss). Erst nach deiner Zustimmung kommst du zu den anderen Seiten; ohne Zustimmung kannst du nichts hochladen und keinen Token anlegen. Ändert sich der Text, musst du der neuen Fassung beim nächsten Besuch erneut zustimmen. Die Zustimmung wird mit Fassung und Zeitpunkt gespeichert und protokolliert.

Nach der Anmeldung siehst du **Meine Plugins**, **Hochladen**, **Registry-Token** und **Nutzungsbedingungen**.

## 2. Registry-Token und Image hochladen

Ins eigene Namensraum pusht Docker mit einem **Token**:

1. Im Portal unter **Registry-Token** eine Bezeichnung und die Gültigkeit (1 bis 365 Tage) angeben und **Token erzeugen**. Der Token wird **nur einmal angezeigt**, danach nicht mehr. Es sind höchstens 10 gültige Token möglich; ein Token lässt sich jederzeit widerrufen.
2. Anmelden (Benutzername = deine Kennung, Passwort = der Token):

```bash
docker login registry.letto.at -u <kennung>
```

3. Image bauen, markieren und pushen:

```bash
docker build -t registry.letto.at/plugins/<kennung>/<plugin>:1.0.0 .
docker push registry.letto.at/plugins/<kennung>/<plugin>:1.0.0
```

Am Ende der Ausgabe steht der **Digest** (`sha256:…`); er kommt in `plugin.json` und in die `yml`. Lesen ist ohne Anmeldung möglich, Schreiben nur in den eigenen Namensraum. Ein Push nach `plugins/<andere-kennung>/` oder `lettohub/` wird abgelehnt.

Alternativ kann das Image im Docker Hub des Entwicklers liegen (`image.source` = `docker.io`). Auch dann wird es über den Digest festgenagelt.

## 3. Paket hochladen

Im Portal unter **Hochladen** die drei Dateien auswählen (siehe [Plugin-Paket](../plugin-paket/index.md)) und **Prüfen und als Entwurf anlegen** wählen. Das Portal prüft:

* das Manifest (Pflichtfelder, `developer` muss dein Anzeigename sein),
* die `yml` und die `conf` gegen die Regeln,
* dass das Image im Manifest tatsächlich unter diesem Digest in der Registry liegt (bei `registry.letto.at`).

Die Prüfung nennt jeden Fehler einzeln. Besteht das Paket, entsteht ein **Entwurf**, der nur für dich sichtbar ist. Zum Schutz vor Missbrauch sind höchstens 20 Plugins je Entwickler und 20 Uploads je Stunde möglich.

## 4. Einreichen und Freigabe

* Beim Entwurf auf **Zur Prüfung einreichen** klicken. Die Version hat dann den Status **eingereicht**.
* Das LeTTo-Team sichtet jede Version von Hand (zusätzlich zur automatischen Prüfung) und **gibt sie frei oder lehnt sie ab**. Beim Freigeben signiert der Plugin-Server das Paket.
* Erst freigegebene Versionen erscheinen im Katalog und damit in den Setup-Services der Server. Nichts wird gelöscht, nur archiviert; jede Aktion wird im Protokoll festgehalten.

| Status | Bedeutung |
|---|---|
| Entwurf | hochgeladen und geprüft, nur für dich sichtbar |
| eingereicht | wartet auf die Sichtung durch das LeTTo-Team |
| freigegeben | im Katalog sichtbar und installierbar |
| abgelehnt | vom Team abgelehnt |
| zurückgezogen | nicht mehr installierbar; installierte Server melden „bitte entfernen“ |

## 5. Neue Version

Eine neue Version ist ein **neues Paket mit höherer `version`** und derselben `id`: neues Image pushen, neuen Digest eintragen, wieder hochladen und einreichen. Die Plugin-Kennung gehört dem Entwickler, der sie zuerst veröffentlicht hat. Frühere Versionen bleiben abrufbar. Ein Administrator sieht im Setup-Service, dass ein Update verfügbar ist, und aktualisiert nach Rückfrage.

## Zurückziehen

Mit **Zurückziehen** nimmst du eine Version aus dem Katalog, zB. wegen eines Sicherheitsproblems. Setup-Services zeigen das Plugin dann als zurückgezogen an, damit Administratoren es entfernen können.

## Regeln der Nutzung

Zunächst werden nur kostenlose Plugins aufgenommen. Was Entwickler dabei zusichern und wofür LeTTo nicht haftet, steht in den [Nutzungsbedingungen](https://plugin.letto.at/pluginserver/nutzungsbedingungen), denen jeder Entwickler im Portal zustimmt.
