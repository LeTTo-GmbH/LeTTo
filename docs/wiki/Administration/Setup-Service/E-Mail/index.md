# Setup-Service: E-Mail

![Email Konfiguration](email-konfiguration.png)

Aufruf: Menü **Konfiguration → E-Mail** auf der [Hauptseite](../Hauptseite/index.md).

Hier wird der Mailserver (SMTP) eingestellt, über den LeTTo Mails verschickt. **Alle Mails des Servers verschickt der Login-Service** über eine
Warteschlange: Bestätigungslinks, [Passwort vergessen](../../../Konfiguration/Passwort-vergessen/index.md), Hinweise und die Mails des Setup-Service
(Datensicherung, Speicherplatz). So gelten die Grenzen des Mailservers für den ganzen Server.

Funktionen, die Mails brauchen, bietet LeTTo erst an, wenn der Versand **geprüft** ist: Eine Test-Mail mit Link muss angekommen und bestätigt
worden sein.

## Buttons

| Button | Wirkung |
|---|---|
| Zurück | in der Kopfzeile: zurück zur Hauptseite; bei ungespeicherten Änderungen mit Rückfrage |
| Aktualisieren | in der Kopfzeile: Einstellungen neu aus der `.env` laden (nicht gespeicherte Eingaben gehen verloren) |
| Speichern | unter den Feldern: Einstellungen in der `.env` speichern und auf der Seite bleiben |
| Services neu starten | startet die Services neu, die die Mail-Einstellungen verwenden (mit Rückfrage, sie sind dabei kurz nicht erreichbar) |
| Test-Mail mit Bestätigungslink senden | Prüfung des Versands über den Login-Service, siehe [Zustand des Mail-Versands](#zustand-des-mail-versands) |
| Zugang direkt testen | schickt mit den **eingegebenen**, noch nicht gespeicherten Werten direkt eine Mail, ohne Warteschlange |

## Mailserver

| Feld | Variable in der `.env` | Bedeutung |
|---|---|---|
| host | `spring_mail_host` | Name des SMTP-Servers, z. B. `smtp.meine-schule.at` |
| Port | `spring_mail_port` | Port des SMTP-Servers, meist 465 (SSL) oder 587 (STARTTLS) |
| Benutzername | `spring_mail_username` | Anmeldename am SMTP-Server |
| password | `spring_mail_password` | Passwort am SMTP-Server (verdeckt, mit dem Auge-Symbol sichtbar) |
| authentication enabled | `spring_mail_properties_mail_smtp_auth` | Anmeldung am SMTP-Server verwenden |
| TTLS enabled | `spring_mail_properties_mail_smtp_starttls_enable` | Verbindung mit STARTTLS verschlüsseln |
| ssl enabled | `spring_mail_properties_mail_smtp_ssl_enable` | Verbindung mit SSL verschlüsseln |
| no reply address | `spring_mail_address_noreply` | Absenderadresse für Mails, auf die nicht geantwortet werden soll |
| reply address | `spring_mail_address_reply` | Adresse für Antworten |

Die Services lesen diese Werte nur beim Start. Unter den Feldern steht, welche Services die Mail-Einstellungen verwenden. Nach dem Speichern
**Services neu starten**, sonst arbeitet der Login-Service mit den alten Werten.

## Grenzen

Viele Mail-Zugänge beschränken die Zahl ausgehender Mails. Der Login-Service hält sich an:

| Feld | Variable in der `.env` | Standard | Bedeutung |
|---|---|---|---|
| Mails je Stunde | `MAIL_MAX_PER_HOUR` | 60 | höchstens so viele Mails in einer Stunde, 0 = keine Grenze |
| Mindestabstand (Sekunden) | `MAIL_MIN_INTERVAL_SEC` | 10 | Zeit zwischen zwei Mails, 0 = kein Abstand |

Mails über der Grenze warten in der Warteschlange und gehen später hinaus. Links (Bestätigung, Passwort vergessen) haben Vorrang vor Hinweisen
und Mails der Datensicherung. Ein Link, der in der Warteschlange abläuft, wird nicht mehr verschickt. Scheitert das Senden, versucht es der
Login-Service nach 1, 5, 15 und 60 Minuten wieder (höchstens 5 Versuche).

## Passwort vergessen

| Feld | Variable in der `.env` | Bedeutung |
|---|---|---|
| Ohne Link für die Rollen | `PASSWORD_RESET_DENY_ROLES` | Schüler, Lehrer bzw. Administratoren bekommen bei „Passwort vergessen“ auf dem ganzen Server keinen Link. Leer = für alle möglich. |

Das ist die Mindestvorgabe des Servers; Schulen können weitere Rollen ausschließen (Setup-Service →
[Schulkonfiguration](../Schulkonfiguration/index.md), Tab Benutzer, oder der Schuladministrator in der App), aber keine freigeben. LDAP-Benutzer
sind immer ausgeschlossen. Die Einstellung gilt nach dem Neustart des Login-Service. Beschreibung für Benutzer:
[Passwort vergessen und E-Mail-Adresse bestätigen](../../../Konfiguration/Passwort-vergessen/index.md).

## Zustand des Mail-Versands

Die Karte zeigt den Zustand, den der Login-Service gespeichert hat:

| Zustand | Bedeutung |
|---|---|
| Kein Mailserver eingetragen | Funktionen mit Mails werden nicht angeboten |
| Ungeprüft (gelb) | Mailserver eingetragen, aber noch keine Test-Mail bestätigt. Funktionen mit Mails werden nicht angeboten. |
| Geprüft (grün) | eine Test-Mail ist angekommen und wurde bestätigt; Funktionen mit Mails werden angeboten |
| Gestört (rot) | mehrere Mails hintereinander (3) konnten nicht versendet werden; Funktionen mit Mails sind ausgeblendet, bis wieder eine Mail hinausgeht |

Darunter stehen Mailserver, Zeitpunkt und Empfänger der Prüfung, eine offene Prüfung, die Warteschlange (wartend, in der letzten Stunde
versendet), die letzte versendete Mail sowie die Zahl der Fehlschläge und der letzte Fehler.

**Prüfen:**

1. Mailserver eintragen, **Speichern** und **Services neu starten**.
2. Bei **Empfänger** eine Adresse eintragen, deren Postfach man lesen kann, und **Test-Mail mit Bestätigungslink senden**.
3. In der Mail den Link öffnen und auf der Seite **Mail-Versand bestätigen** drücken. Der Link ist 24 Stunden gültig.
4. Die Karte zeigt **Geprüft** mit Zeitpunkt und Adresse.

Jede Änderung an Mailserver, Port, Zugang, Verschlüsselung oder Absender hebt die Prüfung auf – danach wieder eine Test-Mail bestätigen.

**Zugang direkt testen** schickt die Mail sofort mit den eingegebenen Werten, ohne Warteschlange. Das zeigt nur, ob der Mailserver die Mail
annimmt (Fehler stehen im Log des Setup-Service) und ändert den Zustand nicht.

Zurück zur Übersicht: [Setup-Service](../index.md)
