# Aktivität beurteilen

LeTTo beurteilt Berechnungs-, Multiple-Choice-, Zuordnungs- und Lückentextfragen automatisch. Der Lehrer kontrolliert
die Ergebnisse in den [Ergebnissen der Aktivität](../Test-Ergebnisse/index.md) und korrigiert sie bei Bedarf – vor allem bei
Freitextfragen, abgegebenen Dateien und fehlerhaften Fragen. Geöffnet werden die Ergebnisse im Menü unter dem Namen der
Aktivität (**Ergebnisse**), über das Listen-Symbol im Dialog [Aktivität bearbeiten](../../Bibliothek/Aktivitaeten/index.md#aktivität-bearbeiten)
der Bibliothek oder über die Note der Aktivität im [Beurteilungskatalog](../../Beurteilungen/Katalog/index.md#online-tests).

## Ergebnisse kontrollieren

![Ergebnisübersicht einer Aktivität](../Test-Ergebnisse/ergebnis-uebersicht.png)

* Die [Tabelle](../Test-Ergebnisse/index.md#tabelle) zeigt für jeden Versuch Punkte, Prozent, Note und das Ergebnis jeder
  Frage (Spalten **Bp.1, Bp.2, …**).
* Die [Beispielansicht](../Test-Ergebnisse/index.md#beispielansicht) zeigt je Frage, wie viele Schüler sie richtig,
  teilweise richtig oder falsch beantwortet haben.
* Die **Statistik** (Diagramm) zeigt die Noten- und Prozentverteilung und die Detailauswertung je Frage, siehe
  [Aktivitäts-Statistiken](../TestStatistik/index.md).

## Einzelne Fragen nachbeurteilen

Ein Klick auf eine Ergebniszelle öffnet die Frage mit den Eingaben des Schülers
(siehe [Ergebnis einer Frage](../Test-Ergebnisse/index.md#ergebnis-einer-frage)):

![Ergebnis einer Frage nachbeurteilen](../Test-Ergebnisse/ergebnis-detaildialog.png)

* Die **erreichten Punkte** jeder Teilfrage können überschrieben werden; die Frage gilt dann als **vom Lehrer beurteilt**
  und wird bei einer automatischen Neubeurteilung nicht verändert.
* **Individuelles Feedback** und eine Feedback-Datei geben dem Schüler eine Rückmeldung zur Frage.
* Mit den Pfeilen geht es zur nächsten Frage desselben Schülers bzw. zum nächsten Schüler bei derselben Frage – so lässt
  sich eine Freitextfrage schnell für die ganze Klasse korrigieren.

## Punkte direkt eintragen

Mit dem **Stift** in der Symbolleiste werden die Punkte je Frage direkt in der Tabelle eingetragen – auch für Schüler ohne
Versuch, zB. bei einem Papiertest (siehe [Punkte eingeben](../Test-Ergebnisse/index.md#punkte-eingeben)).

![Punkte direkt in der Tabelle eingeben](../Test-Ergebnisse/ergebnis-punkte-eingeben.png)

## Fehlerhafte Fragen

Ist eine Frage fehlerhaft, wird sie mit dem **Werkzeug** im Ergebnis-Dialog im [Editor](../../Bibliothek/Editor/index.md)
korrigiert. Danach beurteilt **Daumen hoch** in der Symbolleiste alle Versuche neu (bzw. in den
[Aktionen eines Versuchs](../Test-Ergebnisse/index.md#aktionen-eines-versuchs) nur einen Versuch). Vom Lehrer
festgelegte Beurteilungen bleiben dabei erhalten.

## Abgegebene Dateien und Freitexte

* Die von den Schülern hochgeladenen Dateien einer Frage werden über die Spaltenüberschrift (**Bp.1, Bp.2, …**) als ZIP
  heruntergeladen; korrigierte Dateien werden im Dialog **Import / Export / Druck** wieder hochgeladen
  (siehe [Korrekturen hochladen](../Test-Ergebnisse/index.md#korrekturen-hochladen)).
* Alle Antworten auf Freitextfragen können als JSON exportiert, extern (auch KI-gestützt) beurteilt und wieder
  importiert werden, siehe [Freitext-Export](../../Fragen/FreitextExport/index.md).

## Note im Katalog

Die Note der Aktivität erscheint im [Beurteilungskatalog](../../Beurteilungen/Katalog/index.md#online-tests) des Gegenstandes.
Wie stark sie in die Gesamtnote eingeht, legen die Gewichtung der Aktivität und die
[Beurteilungskonfiguration](../../Konfiguration/Beurteilung/index.md) fest.

### siehe auch

* [Aktivität beenden](../Testbeenden/index.md)
* [Ergebnisse der Aktivität](../Test-Ergebnisse/index.md)
* [Protokoll der Aktivität](../Test-Ergebnisse/index.md#testprotokoll)
