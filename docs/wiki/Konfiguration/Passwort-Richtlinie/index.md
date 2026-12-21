# Passwortregeln und Wartezeit nach Fehlversuchen

LeTTo prüft jedes neue Passwort nach denselben Regeln – egal ob es der Benutzer im Profil ändert, über
[Passwort vergessen](../Passwort-vergessen/index.md) neu setzt, nach einem temporären Passwort festlegt oder ein Lehrer bzw. Administrator es
vergibt. Wer ein Passwort zu oft falsch eingibt, muss eine Weile warten. Lehrer können die Wartezeit aufheben.

> **Stand:** Version 1.3, für Benutzer der Schulen. **LDAP-Benutzer** (Active-Directory-Name eingetragen) sind ausgenommen: ihr Passwort und
> seine Regeln verwaltet die Schule. Die Regeln folgen der Empfehlung NIST SP 800-63B: lieber lang als kompliziert.

## Die Regeln

| Regel | Bedeutung |
|---|---|
| Mindestlänge | **Schüler 10 Zeichen, Lehrer und Administratoren 12 Zeichen** (Vorgabe des Servers). Die Schule kann die Werte erhöhen, aber nicht senken. Wer mehrere Rollen hat, braucht die Länge der strengsten. |
| Höchstlänge | 72 Bytes – bei Buchstaben ohne Umlaute 72 Zeichen, Umlaute und Sonderzeichen zählen doppelt oder mehr. |
| Keine bekannten Passwörter | LeTTo vergleicht mit einer Liste von rund 160 000 häufigen und veröffentlichten Passwörtern (deutsch und englisch). Auch ein bekanntes Wort mit ein paar Ziffern oder Zeichen davor oder dahinter („Sommer2024!“) gilt als bekannt. Die Liste liegt auf dem Server, das Passwort verlässt ihn nicht. |
| Keine einfachen Folgen | z. B. `1234567890`, `aaaaaaaaaa`, Tastaturreihen wie `qwertzuiop`. |
| Nichts Persönliches | Benutzername, Vor- und Nachname, E-Mail-Adresse und Schulkürzel dürfen nicht im Passwort vorkommen (ab 4 Zeichen). |

**Nicht** verlangt werden Sonderzeichen, Ziffern oder Großbuchstaben, und niemand muss sein Passwort regelmäßig wechseln. Ein guter Weg ist ein
Satz oder mehrere Wörter, z. B. „Gruene Wiesen am Bach“ (ein Beispiel – nicht verwenden!).

**Temporäre Passwörter**, die ein Lehrer vergibt, brauchen nur 8 Zeichen. Das Passwort, das der Benutzer danach selbst festlegt, muss alle
Regeln erfüllen.

Die App zeigt die Regeln der eigenen Schule beim Ändern des Passworts an. Erfüllt ein Passwort sie nicht, nennt die Meldung den Grund
(„zu kurz“, „zu bekannt“, „enthält den Namen“ …) und nichts wird gespeichert.

## Bestehende Passwörter

Alte Passwörter bleiben gültig, auch wenn sie die Regeln nicht erfüllen. LeTTo prüft sie bei der Anmeldung (nur dann liegt das Passwort vor):

* Normalerweise erscheint nach der Anmeldung in der App ein **Hinweis** „Ihr Passwort ist unsicher …“ mit dem Grund. Das Passwort lässt sich im
  [Profil](../Mein-Profil/index.md#passwort-ändern) ändern.
* Hat die Schule **„Unsichere Passwörter müssen nach dem Login geändert werden“** eingeschaltet, öffnet die App nach der Anmeldung den Dialog
  **Passwort erneuern** – wie nach einem temporären Passwort. Erst mit einem neuen Passwort nach den Regeln geht es weiter.
* Benutzer mit [zweitem Faktor](../../Administration/Setup-Service/Keycloak/Zweiter-Faktor/index.md) bekommen immer nur den Hinweis: Der
  Dialog käme vor dem zweiten Faktor, das Passwort würde also ohne ihn geändert.

## Einstellungen

| Wer | Wo | Wirkung |
|---|---|---|
| Administrator des Servers | Setup-Service → [.env als Tabelle](../../Administration/Setup-Service/Env-Tabelle/index.md): `PASSWORD_MIN_LENGTH_STUDENT`, `PASSWORD_MIN_LENGTH_TEACHER` (Standard 10 / 12, erlaubt 8–64), `PASSWORD_WEAK_FORCE` (Standard `false`), `LOGIN_FAIL_IP_LIMIT` (Standard 100) | Vorgabe für alle Schulen des Servers, gilt nach dem Neustart des Login-Service |
| Administrator des Servers für eine Schule | Setup-Service → [Schulkonfiguration](../../Administration/Setup-Service/Schulkonfiguration/index.md), Tab **Benutzer**, Karte **Passwort vergessen**, Teil **Kennwortrichtlinie der Schule** | Mindestlängen und Erzwingen für diese Schule |
| Schuladministrator | LeTTo-App → [Benutzer](../Benutzer/index.md) im Admin-Modus, Knopf **Passwort: Richtlinie und „vergessen“**, Teil **Kennwortrichtlinie der Schule** | Mindestlängen und Erzwingen für die eigene Schule |

Eine Mindestlänge bis zur Vorgabe des Servers bedeutet „wie der Server“. Ist das Erzwingen am Server eingeschaltet, kann die Schule es nicht
ausschalten.

## Wartezeit nach Fehlversuchen

Damit niemand Passwörter durchprobieren kann, bremst LeTTo nach falschen Eingaben:

| Fehlversuche (innerhalb von 24 Stunden) | Wartezeit |
|---|---|
| ab 5 | 1 Minute |
| ab 10 | 5 Minuten |
| ab 15 | 15 Minuten nach jedem weiteren Fehlversuch |

* Während der Wartezeit meldet die Anmeldung „Zu viele Fehlversuche. Bitte … Minute(n) warten …“ – auch bei richtigem Passwort.
* Gezählt wird je Schule und Benutzername, auch für Namen, die es nicht gibt. So verrät die Meldung nicht, ob es einen Benutzer gibt.
* Eine richtige Anmeldung setzt den Zähler zurück. Nach 24 Stunden ohne Fehlversuch verfällt er.
* Es gibt **keine dauerhafte Sperre**: Ein Mitschüler kann niemanden aussperren, höchstens kurz aufhalten.
* Zusätzlich gilt eine Grenze je IP-Adresse (Standard 100 Fehlversuche in 10 Minuten, `LOGIN_FAIL_IP_LIMIT`, 0 = aus).
* Die Wartezeit gilt auch beim Ändern des Passworts mit dem alten Passwort und bei der Anmeldung mit einem temporären Passwort.

### Wartezeit aufheben

In der LeTTo-App → [Benutzer](../Benutzer/index.md) den Benutzer öffnen. Die Karte **Anmeldung** (bei SSO **Anmeldung mit SSO und zweiter
Faktor**) zeigt die Fehlversuche und bis wann die Wartezeit läuft. Mit dem Häkchen **Die Person ist anwesend und hat sich ausgewiesen** und dem
Knopf **Wartezeit aufheben** ist sie sofort vorbei.

* **Lehrer** können die Wartezeit bei allen **Schülern** der eigenen Schule aufheben, **Schuladmins** (im Admin-Modus) bei allen Benutzern der
  Schule.
* Der Administrator des Servers kann das im Setup-Service → Schulkonfiguration → Tab **Benutzer** → **2FA** eines Benutzers.
* Jede Aufhebung steht im [Protokoll](../../Administration/Setup-Service/Keycloak/Zweiter-Faktor/index.md#protokoll) der Schule (wer, wen,
  wann, Anwesenheit bestätigt).

Hat der Schüler sein Passwort vergessen, hilft ein temporäres Passwort ([Schülerpasswort setzen](../Schülerpasswortsetzen/index.md)) oder
[Passwort vergessen](../Passwort-vergessen/index.md).

Zurück zur Übersicht: [Konfiguration](../index.md)
