# Fragetypen

Fragen werden in der [Bibliothek](../../Bibliothek/index.md) angelegt und im [Editor](../../Bibliothek/Editor/index.md)
bearbeitet. Der Fragetyp wird beim Anlegen einer neuen Frage gewählt; in der Kachel und in der Titelzeile des Editors
zeigt ein Symbol den Typ. Der untere Bereich des Editors hängt vom Fragetyp ab (siehe
[Fragetypen im Editor](../../Bibliothek/Editor/index.md#fragetypen)).

Die Bilder zeigen jeweils die Frage, wie sie die Schüler sehen (Vorschau in der Bibliothek), und die Frage im Editor.
Die Beispiele stammen aus den DEMO-Fragen der Bibliothek.

| Fragetyp | automatisch beurteilt | Zahlenwerte je Schüler |
|---|---|---|
| [Mehrfachberechnungsfrage](#mehrfachberechnungsfrage) | ja | ja |
| [Berechnungsfrage](#berechnungsfrage) | ja | ja |
| [Zuordnungsfrage](#zuordnungsfrage) | ja | ja (Werte aus Datensätzen) |
| [Multiple-Choice-Frage](#multiple-choice-frage) | ja | ja (Werte aus Datensätzen) |
| [Lückentextfrage](#lückentextfrage) | ja | – |
| [Freitextfrage](#freitextfrage) | nein, der Lehrer beurteilt | – |

## Mehrfachberechnungsfrage
* [Video](https://youtu.be/z_xfPxh33hA)
* Fragen dieses Typs sind sehr flexibel: Eine Frage kann mehrere Teilfragen enthalten. Jede Teilfrage wird im Fragetext
  durch einen `[Qx]`-Tag positioniert (x … Nummer der Teilfrage, im Editor mit **Teilfrage** bzw. **Strg+Q**). Bei der
  Schülereingabe wird der Tag durch ein Eingabefeld ersetzt.
* Die Angabewerte werden mit [Datensätzen](../../Berechnungen/Datensätze/index.md) definiert und variieren von Schüler
  zu Schüler. Alle Variablen werden im Fragetext in geschwungene Klammern gesetzt, zB. `{R1}`; im Maxima-Feld und in der
  Lösung ist die Klammer nicht notwendig.
* Die Teilfragen stehen im Editor in der Tabelle **Teilfragen** mit Punkten, Maxima-Ausdruck, Einheit, Modus, Toleranz
  und Lösung.
* siehe auch: [Berechnungen](../../Berechnungen/index.md), [Korrektur](../Korrektur/index.md),
  [Folgefehlerbehandlung](../Folgefehlerbehandlung/index.md)

![Mehrfachberechnungsfrage aus Sicht der Schüler](mehrfachberechnung-schueler.png)

![Mehrfachberechnungsfrage im Editor](mehrfachberechnung-editor.png)

## Berechnungsfrage
* Eine Berechnungsfrage ist wie die [Mehrfachberechnungsfrage](#mehrfachberechnungsfrage) mit nur einer Teilfrage; das
  Antwortfeld erscheint automatisch.
* Jeder Schüler bekommt eine eigene Angabe. Durch das Drucken kann die Frage auch für Projektangaben verwendet werden.
* [Berechnungen](../../Berechnungen/index.md) erfolgen mit Maxima bzw. dem Parser im Maxima-Feld des
  [Editors](../../Bibliothek/Editor/index.md).
* Für jede Variable wird ein [Datensatz](../../Berechnungen/Datensätzedefinieren/index.md) mit möglichen Werten angelegt;
  alle Werte und Ergebnisse zeigt im Editor **Alle Datensätze und Ergebnisse**.

![Berechnungsfrage aus Sicht der Schüler](berechnung-schueler.png)

![Berechnungsfrage im Editor](berechnung-editor.png)

## Zuordnungsfrage
[Video](https://youtu.be/UUfoF03YkFM)

Die Schüler ordnen den Begriffen auf der linken Seite jeweils einen Begriff der rechten Seite zu. Beide Seiten werden
gemischt. Antworten ohne Partner sind zusätzliche falsche Antworten – so werden Beispiele der Art „2 aus 5“ oder
„4 aus 8“ sehr schnell erstellt.

Im Editor stehen die Paare in der Tabelle **Antworten**: links **Frage (links)**, rechts **Zuordnung (rechts)**.

![Zuordnungsfrage im Editor](zuordnung-editor.png)

Für eine dynamische Frage können Werte aus Datensätzen oder dem Maxima-Feld verwendet werden: Eine Variable `wert` wird
mit `{=wert}` in die Tabelle eingetragen (im Bild `{=n}`, `{=g}`, `{=z}` aus den Datensätzen `n`, `g`, `z`). Auch Bilder
sind als Angabe bzw. Lösung möglich.

Die Schüler sehen die **Offenen Zuordnungen**. Ein Klick auf einen Begriff links und danach auf den passenden Begriff
rechts ordnet die beiden zu; das Paar erscheint unter **Beantwortete Zuordnungen** und kann dort mit einem Klick wieder
gelöst werden.

![Zuordnungsfrage aus Sicht der Schüler](zuordnung-schueler.png)

In der Ergebnisansicht steht neben jeder Schülerantwort die korrekte Antwort. Kommt derselbe Begriff auf der linken
Seite mehrmals vor (zB. „Grober Fehler“ für mehrere Begriffe), ist die Reihenfolge innerhalb dieser Gruppe egal: die
korrekten Antworten werden passend zur Schülerantwort angeordnet, richtige Zuordnungen werden grün angezeigt – genauso
wie bei der Bewertung.

## Multiple-Choice-Frage
[Video](https://youtu.be/NLEePJMMWoE)

Vorteile dieses Fragetyps
* Fragen sind schnell erstellt
* dynamische Gestaltung mit Werten aus Datensätzen oder dem Maxima-Feld möglich (wie bei der Zuordnungsfrage)
* Bilder in Frage und Antwort möglich
* schnelle Beantwortung durch die Schüler

Nach dem Fragetext werden die möglichen Antworten in der Tabelle **Antworten** definiert: Kästchen **richtig**,
Antworttext, Feedback zur Antwort und Prozentwert (richtige Antworten teilen sich 100 %, falsche ziehen ab).

![Multiple-Choice-Frage im Editor](multiple-choice-editor.png)

![Multiple-Choice-Frage aus Sicht der Schüler](multiple-choice-schueler.png)

## Lückentextfrage
[Video](https://youtu.be/qfj6tPgWl0U)

Die Lücken stehen direkt im Fragetext in eckigen Klammern, zB. `[ist,0:soll]` (richtige Antwort „ist“, falsche Antwort „soll“) oder `[Auto]`. Ein Wort
markieren bzw. den Cursor dahinter setzen und **F8** drücken macht es zur Lücke. Unten im Editor wird nur der
**Fragemodus** gewählt: Texteingabe, Drag and Drop, Auswahl (Dropdown) …

![Lückentextfrage im Editor](lueckentext-editor.png)

Im Modus Drag and Drop stehen die Wörter oben und werden in die Lücken gezogen:

![Lückentextfrage aus Sicht der Schüler](lueckentext-schueler.png)

Vorteile der Lückentextfrage
* Frage schnell erstellt
* einheitliches Fragenlayout auch beim Druck der Frage für einen Test auf Papier

## Freitextfrage
[Video](https://youtu.be/drhmdWO2PAE)

Die Schüler beantworten die Frage in einem Textfeld. Zusätzlich können sie ein Foto (**Mit Kamera aufnehmen**, zB. von
einer Handskizze), ein **Bild aus der Zwischenablage** oder eine Bilddatei (**Bild hochladen**) abgeben. Die Bilder stehen
dem Lehrer bei der Beurteilung zur Verfügung.

![Freitextfrage aus Sicht der Schüler](freitext-schueler.png)

![Freitextfrage im Editor](freitext-editor.png)

Vorteile
* Frage schnell erstellt, auch enzyklopädisches Wissen kann abgefragt werden
* Beantwortung auch handschriftlich möglich (Foto)
* einheitliches Fragenlayout beim Druck der Frage für einen Test auf Papier

Nachteile
* keine vollautomatische Beurteilung – der Lehrer beurteilt in den
  [Test-Ergebnissen](../../Tests/Test-Ergebnisse/index.md#ergebnis-einer-frage); alle Antworten können auch exportiert
  und extern (zB. KI-gestützt) beurteilt werden, siehe [Freitext-Export](../FreitextExport/index.md)
* das Feedback an die Schüler kommt erst nach der Beurteilung

### siehe auch

* [Editor der Bibliothek](../../Bibliothek/Editor/index.md)
* [Beispielsammlung Editieren (alte Oberfläche)](../BeispielsammlungEditieren/index.md)
