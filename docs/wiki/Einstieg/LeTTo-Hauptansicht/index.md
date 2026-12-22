# LeTTo-Hauptansicht

Nach dem Login zeigt die **LeTTo-App** links das **Menü** und rechts die gewählte Seite. Oben steht die
**Titelzeile** mit den Knöpfen der Seite. Für Lehrer ist die [Startseite](#startseite-für-lehrer) die Übersicht über
ihre Klassen, Schüler finden ihre Aufgaben im [Dashboard](../../Schueler/Dashboard/index.md).

![LeTTo-Hauptansicht für Lehrer](hauptansicht.png)

1. **Kopf des Menüs** – Schule, angemeldeter Benutzer, Adresse des Servers und der Link zur alten Bibliothek
2. **Menüpunkte**, siehe [Menü für Lehrer](#menü-für-lehrer)
3. **Zuletzt verwendet** – die zuletzt geöffneten Aktivitäten
4. **Sprache** und **Theme** (Design) der App
5. **Klasse** – zeigt die Gegenstände und Aktivitäten der Klasse, siehe [Startseite für Lehrer](#startseite-für-lehrer)
6. **Gegenstände** der Klasse – öffnen den Beurteilungskatalog
7. **Titelzeile** mit den Knöpfen der Seite, siehe [Titelzeile](#titelzeile)

## Titelzeile

| Knopf | Tooltip | Beschreibung |
|---|---|---|
| Pfeil zurück | Zurück | zur vorigen Seite (auf Unterseiten) |
| Haus | Zur Startseite | zur Startseite |
| Lupe | Suche einblenden | Suche in der Seite einblenden (nur auf Seiten mit Suche) |
| Pfeil links / rechts | Menü ein/ausblenden | Menü aus- bzw. einblenden, um mehr Platz für die Seite zu haben |
| Kreis-Pfeil (gelb) | Neu Laden / Refresh | Seite neu laden – während einer Aktivität immer diesen Knopf statt **F5** verwenden |
| Fragezeichen | Hilfe | Hilfe zur aktuellen Seite, siehe [Hilfesystem](../Hilfesystem/index.md) |
| Download | | fertige Exporte und Downloads (erscheint, sobald es welche gibt) |

Manche Seiten haben zusätzliche Knöpfe in der Titelzeile, zB. **Alles anzeigen** in der Ansicht einer Klasse
(siehe [Schuljahr / Gegenstand / Ordner](../../Tests/Schuljahr_neu/index.md#alles-anzeigen)).

## Menü für Lehrer

Oben im Menü stehen die Schule, der Name des angemeldeten Benutzers und die Adresse des LeTTo-Servers. Hat ein Lehrer
oder Administrator die Rolle eines anderen Benutzers angenommen (zB. **Anmelden** als Schüler in den
[Ergebnissen einer Aktivität](../../Tests/Test-Ergebnisse/index.md#aktionen-eines-versuchs)), erscheint **Rolle: …** – ein Klick
darauf wechselt zurück zum ursprünglichen Benutzer.

![Menü für Lehrer mit aufgeklappter Konfiguration](menue-lehrer.png)

| Menüpunkt | Beschreibung |
|---|---|
| **Bibliothek** | Fragensammlung: Ordner, Fragen, Editor und das Zusammenstellen von Aktivitäten, siehe [Bibliothek](../../Bibliothek/index.md) |
| **Startseite** | Klassen und Gegenstände des aktuellen Schuljahres, siehe [Startseite für Lehrer](#startseite-für-lehrer) |
| **Lernmaterialien** | Übungsaufgaben zum selbständigen Lernen (nur wenn es welche gibt), siehe [Lernmaterialien](../../Schueler/Lernmaterialien/index.md) |
| **Akt. Schuljahr** | aufklappbar: alle Klassen des Lehrers im aktuellen Schuljahr; ein Klick zeigt die [Gegenstände und Aktivitäten](../../Tests/Schuljahr_neu/index.md) dieser Klasse |
| **Schuljahre** | aufklappbar: frühere (und allgemein gültige) Schuljahre |
| **Konfiguration** | aufklappbar: [Mein Profil](../../Konfiguration/Mein-Profil/index.md), [Klassenzuordnung](../../Konfiguration/Klassenzuordnung/index.md), [Benutzer](../../Konfiguration/Benutzer/index.md), [Beurteilung](../../Konfiguration/Beurteilung/index.md), [User-Konfiguration](../../Konfiguration/User-Konfiguration/index.md); für Administratoren zusätzlich [Administration](../../admin/index.md), für den globalen Administrator der [Setup-Service](../../Administration/Setup-Service/index.md) |
| **Logout** | vom System abmelden |

Ist eine Aktivität geöffnet, zeigt das Menü darunter ihren Namen mit den Punkten **Ergebnisse**
([Ergebnisse einer Aktivität](../../Tests/Test-Ergebnisse/index.md)), **Einstellungen**
([Aktivität bearbeiten](../../Beurteilungen/Katalog/OnlineAktivitaet/index.md)) und **Fragen bearbeiten**
([Fragen der Aktivität](../../Bibliothek/Aktivitaeten/index.md#fragen-der-aktivität) in der Bibliothek).

![Menü bei geöffneter Aktivität](menue-aktivitaet.png)

Weiter unten folgen:

* **Zuletzt verwendet** – die zuletzt geöffneten Aktivitäten, ein Klick öffnet sie wieder
* **Sprache** – Sprache der App (Deutsch, English, Español, Français, Magyar); ein Klick auf die Flagge öffnet die Auswahl
* **Theme** – Design der App (zB. hell oder dunkel)

Der unauffällige graue Link **Alte Bibliothek (main)** (Tooltip „Die bisherige Bibliothek in main öffnen“) oben im Menü öffnet noch die bisherige Beispielsammlung des
LeTTo-Servers (siehe [Beispielsammlung (alte Oberfläche)](../../Fragen/Beispielsammlung/index.md)).

## Startseite für Lehrer

Die Startseite listet alle **Klassen**, die der Lehrer im aktuellen Schuljahr unterrichtet. Welche Klassen und Gegenstände
das sind, kommt aus der Lehrfächerverteilung; fehlende Zuordnungen (zB. für Supplierstunden) trägt man in der
[Klassenzuordnung](../../Konfiguration/Klassenzuordnung/index.md) selbst ein.

* **Klick auf die Klasse** – zeigt alle Gegenstände des Lehrers in dieser Klasse mit ihren Aktivitäten, Ordnern, Links
  und Dokumenten (siehe [Schuljahr / Gegenstand / Ordner](../../Tests/Schuljahr_neu/index.md)). Dort werden
  Aktivitäten angelegt, gestartet, verschoben und gelöscht.
* **Klick auf einen Gegenstand** rechts in der Zeile – öffnet den [Beurteilungskatalog](../../Beurteilungen/Katalog/index.md)
  dieses Gegenstandes. Gegenstände anderer Lehrer (gemeinsamer Katalog) tragen den Namen des Lehrers in Klammern.

Gibt es für den Lehrer noch kein aktuelles Schuljahr, zeigt die Startseite die vorhandenen Schuljahre zur Auswahl.

## Menü für Schüler

Schüler sehen **Dashboard**, **Startseite**, gegebenenfalls **Info** und **Lernmaterialien**, das aktuelle Schuljahr mit
ihren Gegenständen, die früheren Schuljahre und **Mein Profil** – siehe [Menü - Schüler](../../Schueler/MenueSchueler/index.md).

## Abmelden

Wird die App längere Zeit nicht bedient, wird man automatisch abgemeldet. Bitte trotzdem mit **Logout** abmelden, wenn
der Arbeitsplatz verlassen wird.

### siehe auch

* [Einführung](../Einführung/index.md)
* [Bibliothek](../../Bibliothek/index.md)
* [Schuljahr / Gegenstand / Ordner](../../Tests/Schuljahr_neu/index.md)
* [LeTTo-Hauptansicht der alten Oberfläche](../LeTTo-Hauptansicht-alt/index.md)
