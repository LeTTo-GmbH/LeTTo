# Labor Benotung

**LeTTo** verwaltet die Leistungen der Schülerinnen und Schüler im Laborunterricht im
[Beurteilungskatalog](../../../Beurteilungen/Katalog/index.md) des Laborgegenstandes. Jede Laborübung ist eine
[klassenweise Beurteilung](../Laborübunganlegen/index.md) mit der Beurteilungsart **Labor**, die sich aus Teilnoten
(zB. Prüfung, Mitarbeit, Protokoll) zusammensetzt.

## Beurteilungsschema für das Labor

Wie die Teilnoten zur Note einer Laborübung verrechnet werden, steht im Beurteilungsschema. Es wird in der App unter
**Konfiguration → Beurteilung** bearbeitet (siehe [Beurteilungskonfiguration](../../../Konfiguration/Beurteilung/index.md)).

![Beurteilungsart Labor mit Teilbeurteilungen](../../../Konfiguration/Beurteilung/detail-weitere-beurteilungen.png)

In der Tabelle **Verwendete Beurteilungsarten** die Zeile **Labor** wählen. Rechts stehen die **Bewertungen**
(Notenstufen mit Prozentgrenzen), darunter im Feld **Weitere Beurteilungen** die Teilnoten einer Laborübung, durch
Beistriche getrennt, zB.

`*Prüfung 2, Mitarbeit 4, !Protokoll 3`

| Zeichen | Bedeutung |
|---|---|
| Zahl am Ende | **Gewichtung** der Teilnote. Im Beispiel zählt die Prüfung 2-fach, die Mitarbeit 4-fach und das Protokoll 3-fach. Ohne Zahl gilt 1. |
| `*` | Für diese Teilnote kann eine **Online-Aktivität** angelegt werden (zB. ein Einstiegstest), siehe [Labor Übungstest](../LaborÜbungstest/index.md). Ihre Note wird automatisch übernommen. |
| `!` | **verpflichtende** Teilnote – solange sie fehlt (zB. das Protokoll), gilt die Laborübung als unvollständig und wird im Katalog markiert. |
| `#` | **Gruppenbeurteilung** – die Teilnote kann beim Bewerten mit einem Klick für alle Schüler derselben Gruppe übernommen werden. |

Weitere Einstellungen des Schemas, die für das Labor wichtig sind:

* **Ergebnisse für Schüler** – die Schüler sehen ihren Notenstand.
* **Gruppierung aktivieren** bzw. die Spalte **Gruppe** im Katalog – erleichtert die Verwaltung der Laborgruppen.
* **Summe über Lehrer** – bei Team-Teaching (mehrere Lehrer im Labor) wird je Lehrer ein Summen-Prozentwert gebildet,
  siehe [Gemeinsamer Katalog](../../../Beurteilungen/Katalog/index.md#gemeinsamer-katalog).

**Vorsicht beim globalen Labor-Schema:** Ein globales Schema gilt für alle Lehrer, die es verwenden. Für ein eigenes
Labor-Schema das Schema mit **Kopieren** kopieren und die Kopie anpassen; sie kann dann bei anderen Gegenständen
verwendet werden.

## Labornoten eintragen

Ein Klick auf die Zelle eines Schülers in der Spalte der Laborübung öffnet den Dialog
[Klassenbeurteilung bewerten](../../../Beurteilungen/Katalog/KlassenbeurteilungBewerten/index.md):

![Note einer Laborübung eintragen](../../../Beurteilungen/Katalog/KlassenbeurteilungBewerten/klassenbeurteilung-bewerten.png)

* Für jede Teilnote aus dem Schema gibt es eine Zeile; in Klammern steht ihre Gewichtung. Rechts davon zeigt LeTTo den
  Prozentwert und die Note.
* Bei einer Gruppenbeurteilung (`#`) überträgt das **Personengruppen-Symbol** die Teilnote auf alle Schüler derselben
  Gruppe.
* **∑** zeigt die errechnete Note der Laborübung. Im Feld **Prozent / Note** kann sie überschrieben bzw. als
  Summennote direkt eingegeben werden.
* Teilnoten mit Online-Aktivität werden aus der Aktivität übernommen.

## Gewichtung der Lehrernoten bei Team-Teaching

Unterrichten mehrere Lehrer das Labor, können ihre Noten im gemeinsamen Katalog unterschiedlich gewichtet werden – siehe
[Gewichtung der Lehrer](../../../Beurteilungen/Katalog/index.md#gewichtung-der-lehrer). Solange die Gewichtung nicht
verändert wird, zählen alle Lehrernoten gleich.

### siehe auch

* [Laborübung anlegen](../Laborübunganlegen/index.md)
* [Labor Übungstest](../LaborÜbungstest/index.md)
* [Labor Benotung in der alten Oberfläche](../LaborBenotung-alt/index.md)
