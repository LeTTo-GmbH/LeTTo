# Fragen in der Bibliothek

Die Fragen des geöffneten Ordners werden in der [Bibliothek](../index.md) als **Kacheln** mit einem Vorschaubild angezeigt.
Die Größe der Kacheln wird mit dem Schieberegler rechts oben eingestellt (siehe [Bibliothek](../index.md)).

## Kachel einer Frage

![Kachel einer Frage](kachel.png)

1. **Fragetyp** als Symbol (Berechnungsfrage, Zuordnungsfrage, Multiple-Choice, Freitext, Lückentext, siehe
   [Fragetypen](../../Fragen/Fragetypen/index.md))
2. **Name der Frage** – ein Klick auf die Titelzeile **markiert** die Frage (blau). Mit **Strg** werden weitere Fragen dazu
   markiert bzw. wieder entfernt, mit **Umschalt** ein ganzer Bereich. Markierte Fragen werden mit **Strg+C** kopiert bzw.
   mit **Strg+X** ausgeschnitten.
3. **Kennzeichnung** der Frage (siehe [Kennzeichnung](#kennzeichnung)):
   rotes Rufzeichen = fehlerhaft, Sanduhr = in Bearbeitung, grünes Häkchen = kontrolliert, Schloss = gesperrt
4. **Aktionen** – öffnet das [Kontextmenü](#kontextmenü) (wie die rechte Maustaste)
5. **Vorschaubild** – ein Klick öffnet die [Vorschau](#vorschau). Fehlt das Bild, wird es beim ersten Öffnen der Vorschau
   erzeugt.
6. **Bearbeiten** – öffnet die Frage im [Editor](../Editor/index.md)
7. **Punkte** der Frage

Wird gerade eine [Aktivität bearbeitet](../Aktivitaeten/index.md), haben die Kacheln unten zusätzlich den Knopf
**+ Aktivität**, und Fragen, die schon in einer anderen Aktivität dieses Fachs verwendet werden, sind mit
**Schon verwendet in …** gekennzeichnet.

## Sortierung der Ansicht

Der Knopf mit den Pfeilen über den Kacheln (Tooltip „Fragen sortieren“) öffnet ein Menü, das die **Anzeige** der Fragen
sortiert – die Reihenfolge im Ordner bleibt dabei unverändert:

* **wie im Ordner** – die gespeicherte Reihenfolge (der Knopf ist dann grau)
* **nach Nummer im Namen**, **nach Kennung (A, B, C, H, T, E)**, **nach Fragetyp**, **nach Name (ohne Kennung)**
* **Kennung im Namen anzeigen** bzw. **ausblenden** – zeigt die Namen mit oder ohne vorangestellte Kennung und Nummer
* **Was bedeuten Kennung und Nummer?** – Erklärung: Kennung und Nummer sind Teil des Fragennamens, zB.
  „B-012-Ohmsches Gesetz“. Der Buchstabe ist die Kennung (A leicht, B mittel, C schwer, H HTML-Frage, T Theorie mit
  Interaktion, E Prüfungsfrage – nicht im Übungsmaterial, I Bild/Kachel), danach folgt eine mindestens dreistellige Nummer.
* **Diese Sortierung als Reihenfolge im Ordner speichern** – übernimmt die angezeigte Reihenfolge dauerhaft in den Ordner
* **Nummern nach dieser Reihenfolge neu vergeben** – nummeriert die Fragen 1, 2, 3 … in der Reihenfolge im Ordner neu
  (nach Rückfrage; gesperrte Fragen oder Fragen ohne Rechte bleiben unverändert)

Wird bei einer abweichenden Sortierung eine Frage verschoben, fragt die Bibliothek, ob die angezeigte Reihenfolge zur
Reihenfolge im Ordner werden soll (**Übernehmen und verschieben**).

## Fragen verschieben

Kacheln werden mit der Maus gezogen (am Handy: kurz halten und ziehen):

* innerhalb des Ordners – die **Reihenfolge** der Fragen ändern,
* auf einen Ordner im Ordnerbaum oder eine Ordner-Kachel – die Frage in diesen Ordner **verschieben**.

## Neue Frage

Der runde **+**-Knopf rechts unten öffnet das Menü **Neu anlegen** für den geöffneten Ordner:

* **Neuer Ordner** – Unterordner anlegen (siehe [Ordner](../Ordner/index.md))
* **Fragetyp** (Mehrfach-Berechnungsfrage, Zuordnung, Multiple Choice, Freitext, Lückentext) – neue Frage dieses Typs
  anlegen; nach dem Namen öffnet sich der [Editor](../Editor/index.md)
* **Daten importieren** – Fragen aus einer LeTTo- oder Moodle-XML-Datei in den Ordner importieren

![Neu anlegen](neue-frage.png)

## Kontextmenü

Das Kontextmenü einer Frage öffnet sich mit der **rechten Maustaste** auf die Kachel, über die **drei Punkte** in der
Titelzeile oder am Handy mit einem **langen Druck**. Es enthält nur die Einträge, für die man im Ordner die Rechte hat.

![Kontextmenü einer Frage](frage-menue.png)

* **Frage bearbeiten** – öffnet den [Editor](../Editor/index.md)
* **Vorschau** – siehe [Vorschau](#vorschau)
* **Zu einer Aktivität hinzufügen …** – die Frage in eine Online-Aktivität übernehmen (siehe
  [Aktivitäten](../Aktivitaeten/index.md))
* **Kopieren (Strg+C)** / **Ausschneiden (Strg+X)** – die Frage in die Zwischenablage legen. Der Inhalt der
  Zwischenablage wird in der Pfadzeile angezeigt. Eingefügt wird über das Kontextmenü einer anderen Frage
  (**Einfügen am Ende**, **Einfügen vor dieser Frage**, **Frage verlinken**) oder des Ordners.
* **Frage duplizieren** – Kopie der Frage direkt dahinter
* **Frage kennzeichnen** – siehe [Kennzeichnung](#kennzeichnung)
* **Drucken / Exportieren …** – **Frage drucken** (PDF), **Als RDP-Frage drucken** (Angabe für die Reife- und
  Diplomprüfung) und **Frage exportieren (LeTTo-Datei)**
* **Penalty für Fragen setzen** – Abzug bei falscher Antwort in Rechen- bzw. Hausübungen
* **Frage neu rendern** – Vorschaubild der Kachel neu erzeugen
* **Anzeige Verwendung in Aktivitäten** – in welchen Aktivitäten die Frage vorkommt
* **Zeige Originalfrage** – nur bei verlinkten Fragen: öffnet den Ordner der eigentlichen Frage
* **Fragen sortieren** – alle Fragen des Ordners alphabetisch sortieren
* **Mehrere auswählen** – siehe [Mehrere Fragen auswählen](#mehrere-fragen-auswählen)
* **Frage löschen**

## Mehrere Fragen auswählen

Über **Mehrere auswählen** im Kontextmenü bekommen alle Kacheln ein Kästchen. Ein Klick auf eine Kachel wählt sie aus
bzw. ab, unten erscheint eine Leiste mit den Aktionen für alle ausgewählten Fragen.

![Mehrere Fragen ausgewählt](auswahl.png)

1. **Kästchen** zum Auswählen – ausgewählte Fragen sind blau hinterlegt
2. **Auswahl beenden**
3. **Alle** Fragen des Ordners auswählen
4. **Kopieren** in die Zwischenablage
5. **Ausschneiden** (zum Verschieben in einen anderen Ordner)
6. **Penalty** für alle ausgewählten Fragen setzen
7. **Löschen**
8. **Zur Aktivität hinzufügen** – alle ausgewählten Fragen in eine Aktivität übernehmen; ist noch keine Aktivität in
   Bearbeitung, wird sie im Dialog [Aktivität bearbeiten](../Aktivitaeten/index.md) gewählt oder neu angelegt

## Vorschau

Ein Klick auf das Vorschaubild öffnet die Frage so, wie sie die Schüler sehen.

![Vorschau einer Frage](vorschau.png)

1. **Datensatz** – mit den Pfeilen werden die Zahlenwerte der verschiedenen [Datensätze](../../Berechnungen/Datensätze/index.md)
   durchgeschaltet
2. **Kennzeichnen** – siehe [Kennzeichnung](#kennzeichnung)
3. **Bearbeiten** – öffnet die Frage im [Editor](../Editor/index.md)
4. **Hilfe**
5. **Prüfen** – die eingegebenen Antworten beurteilen, wie es ein Schüler im Übungsmodus sieht
6. **Ergebnisse** – die richtigen Ergebnisse einblenden

Neben **Prüfen** und **Ergebnisse** blättern die beiden Pfeile zur **vorherigen bzw. nächsten Frage** des Ordners – in der
Reihenfolge, in der die Kacheln angezeigt werden. Der Datensatz beginnt dabei wieder bei 0. Fragen eines fremden Servers
(Exchange, Demo) haben keine Pfeile.

![Fuß der Vorschau mit vor/zurück](vorschau-blaettern.png)

Die **zuletzt angesehene bzw. bearbeitete Frage** bekommt in der Bibliothek einen **grauen Rahmen** (wie die zuletzt
geöffnete Frage einer Aktivität). Nach dem Blättern in der Vorschau wird ihre Kachel in den sichtbaren Bereich geholt.

## Kennzeichnung

Mit der Kennzeichnung wird der Zustand einer Frage festgehalten, zB. wenn ein Fehler gefunden wurde oder die Frage
kontrolliert ist. Die Kennzeichnung erscheint als Symbol in der Kachel und in der Kopfzeile des Editors.

![Kennzeichnung einer Frage](kennzeichnung.png)

1. **Beschreibung** – Fehlerbeschreibung bzw. Kommentar zur Frage (wird beim Darüberfahren über das Symbol angezeigt)
2. **Frage fehlerhaft** – rotes Rufzeichen
3. **Frage in Bearbeitung** – graue Sanduhr
4. **Frage kontrolliert** – grünes Häkchen
5. **Frage sperren** – Schloss, die Frage kann nicht mehr geändert werden

Ein Klick auf einen Status speichert die Kennzeichnung sofort. Ist die Frage schon gekennzeichnet, gibt es zusätzlich
**Kommentar entfernen**, um die Kennzeichnung wieder zu löschen.

### siehe auch

* [Ordner](../Ordner/index.md)
* [Editor](../Editor/index.md)
* [Fragenliste (alte Oberfläche)](../../Fragen/Fragenliste/index.md)
