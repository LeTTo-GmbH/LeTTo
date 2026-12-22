# Test-Ergebnisse / Aktivität-Ergebnisse

Die Ergebnisübersicht zeigt alle Versuche einer Online-Aktivität (Test, Hausübung, Abgabe …) mit Punkten, Note und den
Ergebnissen jeder einzelnen Frage. Sie wird über den Menüpunkt **Ergebnisse** der Aktivität geöffnet.

Die Namen der Schüler sind in den Screenshots durch „Schüler 1, 2, …“ ersetzt.

![Ergebnisübersicht einer Aktivität](ergebnis-uebersicht.png)

## Symbolleiste

Rechts oben über der Tabelle:

* **Beurteilungen** – öffnet alle Beurteilungen dieses Gegenstandes (Katalog).
* **Daumen hoch** – alle Versuche neu beurteilen (Rückfrage „Alle Versuche neu beurteilen“, mit **Abbrechen** ohne
  Änderung). Vom Lehrer festgelegte Beurteilungen bleiben erhalten.
* **Diagramm** – Dialog **Statistikauswertung** über alle Noten und Prozentwerte, dort auch das
  [Testprotokoll](#testprotokoll).
* **Raster** (nur bei [gruppierten Fragen](../FragenGruppieren/index.md)) – gruppierte Fragen gemeinsam oder jede Frage
  einzeln anzeigen.
* **Pfeile im Kreis** (Tooltip „Polling der Aktivitäts-Ergebnisse ein-/ausschalten“) – automatisches Aktualisieren
  (Polling) der Ergebnisse ein- und ausschalten; sinnvoll, während
  eine Aktivität läuft.
* **Liste** (Tooltip „Beispielnummern der Schüler ein-/ausblenden“) – die Beispielnummern der Schüler (Reihenfolge, in der der Schüler die Frage bekommen hat) in den
  Ergebniszellen ein- oder ausblenden.
* **Stift** (Tooltip „Eingabemodus: Punkte je Beispiel direkt in der Tabelle eintragen …“) – Eingabemodus
  **Punkte eingeben**: die Punkte je Frage direkt in der Tabelle eintragen, auch ohne
  Versuch (Papiertest), siehe [Punkte eingeben](#punkte-eingeben).
* **Uhr** (nur bei laufender Aktivität mit Zeitbegrenzung) – **Arbeitszeit verlängern**: neue Dauer in Minuten
  (1–600). Die Schüler bekommen die neue Zeit ohne Neuladen mit dem Hinweis „Die Arbeitszeit wurde auf … Minuten
  verlängert“.
* **Stopp** – Aktivität beenden und die Ergebnisse für die Schüler freigeben. Das Symbol zeigt den Zustand der
  Aktivität (siehe [Aktivität beenden](#aktivität-beenden)).
* **Teilen** (Tooltip „Datenimport / Export der Aktivitäts-Ergebnisse“) – Dialog
  [Import / Export / Druck](#import--export--druck) für die Ergebnisse. Die von den Schülern **abgegebenen Dateien**
  werden nicht hier, sondern je Frage heruntergeladen: Klick auf die Spaltenüberschrift der Frage (Bp.1, Bp.2, …) und
  dort „Alle Schülerdokumente als ZIP downloaden“ (siehe [Tabelle](#tabelle)).
* **Bilder / Raster** (violett, ganz rechts; Tooltip „Ansicht nach Beispielen: Vorschau und Ergebnisse der Klasse je
  Beispiel“) – zwischen der Tabelle und der [Beispielansicht](#beispielansicht) umschalten.
* **Pfeil nach oben** (Tooltip „Toolbars ausblenden“) – Symbolleisten ausblenden, um mehr Platz für die Tabelle zu haben; eingeblendet werden sie
  wieder über das Auge-Symbol rechts oben.

## Tabelle

* **Name** – Name des Schülers, beim Darüberfahren wird das Foto angezeigt. Ein Klick auf die Spaltenüberschrift sortiert
  nach dem Namen (siehe [Sortierung](#sortierung)).
* **G** – Schülergruppe (nur, wenn die Klasse in Gruppen geteilt ist).
* **Punkte** – erreichte / mögliche Punkte und Prozentwert. „-----“ bedeutet, dass der Schüler die Aktivität noch nicht
  gestartet hat, „Test blockiert“, dass sie für ihn gesperrt wurde.
* **Note** – Note des Versuchs; sie wird erst angezeigt, wenn der Versuch abgeschlossen ist.
* **Bp.1, Bp.2, …** bzw. **Gr.1, …** – eine Spalte je Frage bzw. Fragengruppe mit den Punkten, in der Reihenfolge der
  Fragen in der Aktivität; eine Fragengruppe steht an der Position ihrer ersten Frage. Unter der Bezeichnung
  stehen die möglichen Punkte; beim Darüberfahren werden die Fragen der Spalte angezeigt. Ein Klick auf die
  Spaltenüberschrift öffnet einen Dialog, in dem für diese Frage bei allen Schülern
  * die **Punkte geändert** und alle Versuche neu beurteilt,
  * alle Versuche **neu beurteilt** (wahlweise auch die vom Lehrer beurteilten) und
  * alle **abgegebenen Dateien als ZIP** heruntergeladen werden können („Alle Schülerdokumente als ZIP downloaden“).

In den Ergebniszellen bedeutet:

* **grün** – richtig gelöst, **dunkelgrün** – vom Lehrer als richtig beurteilt
* **gelb** – teilweise richtig
* **rot** – falsch
* **grau** – noch nicht beurteilt (zB. gespeichert, aber noch nicht abgegeben)
* **violetter Rahmen** – die Frage, die der Schüler zuletzt geöffnet hat (während einer laufenden Aktivität die gerade
  bearbeitete Frage)
* **blaues Dokument-Symbol** – vom Schüler abgegebene Datei, **gelbes Dokument-Symbol** – Korrektur- bzw.
  Feedback-Datei des Lehrers; ein Klick lädt die Datei herunter.

Eine **rot hinterlegte Zeile** zeigt einen **Fokusverlust** an: Der Schüler hat im geschützten Modus die Aktivität
verlassen. Über das rote Schloss-Symbol links oben wird der Fokusverlust für alle Teilnehmer aufgehoben, für einen
einzelnen Schüler über die Aktionen seines Versuchs.

Angezeigt werden die Schüler des Katalogs: Ist im Katalog eine
[Schülerauswahl bzw. weitere Klassen](../../Beurteilungen/Katalog/Anzeigekonfiguration/index.md#klassen-und-schüler)
festgelegt, gilt sie auch hier.

## Beispielansicht

Statt der Tabelle je Schüler zeigt die Beispielansicht **je Beispiel eine Kachel** mit dem Vorschaubild der Frage und den
zusammengefassten Ergebnissen der Klasse. Umgeschaltet wird mit dem violetten Knopf ganz rechts in der Symbolleiste.

![Beispielansicht](beispielansicht.png)

Jede Kachel zeigt:

* **Nummer** des Beispiels in der Aktivität (bei [gruppierten Fragen](../FragenGruppieren/index.md) zB. „G1.2“), Name und
  mögliche Punkte
* das **Vorschaubild** der Frage
* einen **Balken** und die **Anzahl der Schüler** je Ergebnis: richtig (grün), teilweise richtig (gelb), falsch (rot),
  nicht beurteilt (violett, Eingabe vorhanden, aber noch nicht beurteilt), nicht beantwortet (grau), nicht gestartet
* **Ø** – durchschnittliche Punkte der bearbeiteten Versuche
* das **Personen-Symbol** mit der Zahl der Schüler, die das Beispiel gerade geöffnet haben
* die **Hand** – alle Schüler auf dieses Beispiel bringen (siehe [Schüler auf ein Beispiel bringen](#schüler-auf-ein-beispiel-bringen))

Ein **Klick auf die Kachel** öffnet das Beispiel: links die Schüler (nach Ergebnis filterbar, mit Pfeil auf/ab blättern),
rechts die Frage mit den **Eingaben des gewählten Schülers und den richtigen Ergebnissen**. „Bewerten“ öffnet den
Dialog [Ergebnis einer Frage](#ergebnis-einer-frage).

### Leiste über den Kacheln

* **‹ Auswahl ›** – „Ganze Klasse“ oder ein einzelner Schüler (siehe [Einzelansicht](#einzelansicht)); mit den Pfeilen
  blättert man zum vorigen bzw. nächsten Schüler.
* **Kachelgröße** (– Regler +) – wie in der [Bibliothek](../../Bibliothek/Fragen/index.md); die Einstellung gilt für
  Bibliothek, Aktivitäten und Beispielansicht gemeinsam. Doppelklick setzt die Standardgröße.
* **Nicht gestartete ausblenden / einblenden (n)** – Schüler, die die Aktivität noch nicht gestartet haben, in Kacheln,
  Zählern, Legende und Schülerauswahl aus- bzw. wieder einblenden. Die Einstellung wird im Browser gemerkt.
* **Still auswerten (n)** – siehe [Stille Auswertung](#stille-auswertung).

Darunter steht die **Legende** der Farben, rechts die Zahl der Schüler, die gerade arbeiten (offener Versuch).

Am Handy zeigt die Leiste nur Symbole (der Text steht im Tooltip), die Kachelgröße entfällt, die Kacheln stehen untereinander.

### Einzelansicht

Wird in der Auswahl ein Schüler gewählt, zeigen die Kacheln **seine Ergebnisse**: farbiger Rand nach dem Ergebnis,
Punkte, seine Eingaben und „gerade geöffnet“ beim Beispiel, an dem er gerade arbeitet. Die Leiste zeigt zusätzlich die
Position in der Liste (zB. 1 / 28), den Stand des Versuchs (läuft, abgegeben, gesperrt), Punkte, Prozent und Note; die
Legende zählt seine Ergebnisse. Fragen einer Gruppe „m aus n“, die der Schüler nicht bekommen hat, werden weggelassen.
Ein Klick auf eine Kachel öffnet das Beispiel gleich mit diesem Schüler. **Ganze Klasse** kehrt zur Übersicht zurück.

![Einzelansicht eines Schülers](beispielansicht-einzel.png)

### Stille Auswertung

Antworten, die ein Schüler schon eingegeben, aber noch nicht beurteilen lassen hat (zB. bei Aktivitäten ohne Prüfen),
zählen als **nicht beurteilt**. Der Knopf **Still auswerten (n)** beurteilt diese Antworten – in der Einzelansicht nur die
des gewählten Schülers:

* Die Beurteilung wird **nicht gespeichert**: Der Schüler sieht davon nichts, seine Punkte, die Zahl seiner
  Prüfversuche und der Versuch bleiben unverändert.
* Die Ergebnisse fließen in Balken, Zähler und Durchschnitt ein und sind als **vorläufig** gekennzeichnet (Auge-Symbol
  mit Zahl auf der Kachel, Hinweis in der Legende, „vorläufig“ in der Einzelansicht).
* Ausgewertet wird nur auf Knopfdruck, in Paketen mit Fortschrittsbalken; ein weiterer Klick bricht ab. Ein erneuter
  Klick schickt nur neue bzw. inzwischen geänderte Antworten. Ändert ein Schüler seine Antwort, gilt sie wieder als nicht
  beurteilt.
* Schon beurteilte Antworten (auch vom Lehrer beurteilte) werden nicht verändert.

### Schüler auf ein Beispiel bringen

Die **Hand** auf einer Kachel bringt alle Schüler mit offenem Versuch auf dieses Beispiel, zB. um ein Beispiel gemeinsam
zu besprechen. Nach der Rückfrage wird die aktuelle Eingabe der Schüler gespeichert und sie wechseln innerhalb weniger
Sekunden auf das Beispiel. Sie bleiben dort (die Fragenliste ist gesperrt), bis der Lehrer **Freigeben** klickt.

![Rückfrage vor dem Steuern](beispielansicht-steuern.png)

* Gibt es im Gegenstand **Schülergruppen**, wählt man in der Rückfrage die Gruppen, die auf das Beispiel gebracht werden
  (mit der Zahl der offenen Versuche je Gruppe, eventuell „ohne Gruppe“). Die anderen Schüler arbeiten frei weiter. Sind
  alle Gruppen gewählt, gilt es wie ohne Gruppen für alle.
* Solange gesteuert wird, steht über den Kacheln ein Hinweis („Alle Schüler werden bei Beispiel … gehalten“ bzw. die
  gewählten Gruppen) mit der Zahl der Schüler, die schon dort sind, und dem Knopf **Freigeben**. Die Ergebnisse werden
  dabei laufend aktualisiert.
* Schüler, die ihren Versuch erst später fortsetzen, kommen ebenfalls auf das Beispiel.

## Punkte eingeben

Der Stift in der Symbolleiste schaltet den Eingabemodus ein und aus:

![Knopf Punkte eingeben](ergebnis-knopf-punkte-eingeben.png)

Im Eingabemodus wird jede Spalte **Bp.1, Bp.2, …** zu einem Zahlenfeld. So können die Ergebnisse eines Tests in
Tabellenform eingetragen werden, zB. wenn LeTTo nur zum Mitteilen der Ergebnisse eines Papiertests verwendet wird.

![Eingabemodus Punkte eingeben](ergebnis-punkte-eingeben.png)

* Erlaubt sind 0 bis zu den möglichen Punkten der Frage, als Dezimaltrenner Komma oder Punkt.
* **Tab** bzw. **Enter** springt in das nächste Feld, **Shift+Enter** zurück, **Pfeil auf/ab** in dieselbe Spalte
  der vorigen bzw. nächsten Zeile, **Esc** setzt den Wert zurück. Ein leeres Feld behält den bisherigen Wert.
* Gespeichert wird beim Verlassen des Feldes. **Punkte**, Prozentwert und **Note** der Zeile werden sofort aktualisiert.
* Die Punkte werden anteilig auf die Teilfragen verteilt und gelten als **vom Lehrer beurteilt**.
* Hat ein Schüler noch keinen Versuch, wird beim ersten Eintrag ein Versuch angelegt und sofort abgeschlossen
  (die Note wird angezeigt, der Schüler kann den Versuch nicht mehr bearbeiten).
* Während der Eingabemodus aktiv ist, ist das automatische Aktualisieren (Polling) ausgeschaltet. Ein Klick auf eine
  Ergebniszelle öffnet den Detail-Dialog nur außerhalb des Eingabemodus.

## Import / Export / Druck

Der Dialog (Symbol **Teilen** in der Symbolleiste) hat oben vier Bereiche:

| Bereich | Inhalt |
|---|---|
| **PDF** | Dokument mit den Angaben bzw. Lösungen der Schüler erzeugen |
| **Excel** | Ergebnisse als Tabelle exportieren (Excel oder CSV) |
| **Dateien** | Dateien der Aktivität |
| **Korrekturen** | korrigierte Dateien als ZIP hochladen, siehe [Korrekturen hochladen](#korrekturen-hochladen) |

**PDF** – unter „Auswahl der Einstellungen für Dokumenterzeugung“ die Art des Ausdrucks:

* **Ausdruck nur mit Fragen** – nur der Fragetext der Angaben (zB. für einen Papiertest)
* **Ausdruck mit Antworten** – Frage und richtige Antwort (Lösung)
* **Ausdruck mit Antwort und Lösungsweg** – zusätzlich die Berechnungsformel
* **komplett mit Info** – Frage, Antwort, Berechnungsformel und die Info-Elemente der Fragen
* **Prüfungseinsichtnahme (ohne MultipleChoice und Zuordnung mit Schülerlösungen)** – für die Einsicht der Schüler:
  mit ihren eigenen Ergebnissen, aber ohne Multiple-Choice- und Zuordnungsfragen

Unter „Konfiguration der Ausgabe“: **Neue Seite pro Beispiel** und **Trennlinien nach Beispiel**.

**Excel** – welche Versuche exportiert werden (**Alle**, **Begonnene**, bei mehreren Versuchen der **Bester** oder
**Erster**), das **Dateiformat** (Excel oder CSV) und als **Zusatz-Infos** die **eMail-Adresse** und die
**Benutzerkennung** der Schüler.

Der Dialog wird mit **Abbrechen** bzw. dem Kreuz oben rechts geschlossen.

## Korrekturen hochladen

Korrigierte Dateien werden im Dialog **Import / Export / Druck** (Symbol **Teilen**) als ZIP-Datei hochgeladen. Die
Dateinamen müssen dem Muster der heruntergeladenen Schülerdokumente entsprechen (sie enthalten die Nummer des
Testdetails); jede Datei wird der passenden Frage des Schülers zugeordnet und erscheint als **gelbes Dokument-Symbol**.

* Versteckte Einträge im ZIP werden ignoriert: `__MACOSX/…` und `._…` (ZIP-Dateien vom Mac), Dateien mit `.` am
  Anfang, `Thumbs.db`, `desktop.ini`.
* Ein bereits vorhandenes `korr_` im Dateinamen wird nicht verdoppelt; wird dieselbe Korrektur nochmals hochgeladen,
  ersetzt sie die bisherige.
* Die Zuordnung wird gegen den Test geprüft. Dateien, die keiner Frage dieses Tests zugeordnet werden können, werden mit
  einer Meldung übersprungen.

## Sortierung

Ein Klick auf die Spaltenüberschrift **Name**, **G** (Schülergruppe) oder **Punkte** sortiert die Liste, ein weiterer
Klick kehrt die Richtung um. Ohne gewählte Sortierung wird nach der Schülergruppe (falls vorhanden) und dann nach dem
Namen sortiert.

* Die gewählte Sortierung **bleibt beim automatischen Aktualisieren (Polling) erhalten** und wird im Browser
  **gemerkt** – sie gilt auch beim nächsten Öffnen einer Ergebnisseite.
* Bei gleichem Wert wird nach dem Namen und danach nach dem Startzeitpunkt sortiert
  (siehe [Mehrere Versuche derselben Person](#mehrere-versuche-derselben-person)).

## Aktivität beenden

Der **Stopp**-Knopf in der Symbolleiste (ebenso im [Klassenzimmer](../../Schueler/AktivitaetStart/index.md#ansicht-des-lehrers))
zeigt drei Zustände:

| Symbol | Zustand | Klick |
|---|---|---|
| rotes Stopp-Symbol, Umriss | Aktivität läuft | öffnet den Bereich „Aktivität beenden und Ergebnisse freigeben …“ |
| rotes Stopp-Symbol, gefüllt | Beenden-Bereich ist geöffnet | schließt den Bereich wieder |
| grünes Häkchen | Aktivität ist beendet, der Tooltip zeigt das Datum | erneut beenden bzw. neu beurteilen |

Grün bedeutet also immer: Die Aktivität ist beendet. Nach dem Beenden wird die Seite mit dem neuen Zustand neu geladen.

## Aktionen eines Versuchs

Ein Klick auf eine Zeile zeigt darunter eine Leiste mit dem Namen, dem **Startzeitpunkt** des Versuchs und den Aktionen:

![Aktionen eines Versuchs](ergebnis-versuch-aktionen.png)

* **rotes X** – Versuch löschen
* **Daumen hoch** – diesen Versuch neu beurteilen (Lehrer-Beurteilungen bleiben erhalten)
* **Schloss** – abgeschlossenen Versuch wieder für Eingaben öffnen bzw. (rot) den Fokusverlust aufheben
* **Stopp** (nur bei laufendem Versuch) – Versuch beenden und beurteilen
* **Dokument** – PDF des Versuchs erstellen
* **Abmelden** (rotes Symbol, wie überall in LeTTo) – den Schüler abmelden
* **Anmelden** – als dieser Schüler einloggen (Rolle wechseln)

Hat ein Schüler noch keinen Versuch, kann für ihn ein Versuch **angelegt** oder die Aktivität für ihn **blockiert**
werden. Ist für die Aktivität eine fixe Reihenfolge der Fragen eingestellt, kann zusätzlich die Startfrage festgelegt
werden.

## Mehrere Versuche derselben Person

Hat eine Person eine Aktivität mehrmals durchgeführt (zB. bei mehreren erlaubten Versuchen oder bei Abgaben von Dateien),
wird **jeder Versuch in einer eigenen Zeile** angezeigt. Die Zeilen derselben Person stehen untereinander.

* Die Versuche werden nach dem **Startzeitpunkt** geordnet und dann nach dem Namen sortiert. Bei derselben Person steht
  daher immer der **ältere Versuch oben und der neuere unten**.
* Das gilt auch, wenn die Übersicht nach einer anderen Spalte (zB. Note) sortiert wird: Bei gleichem Wert bleibt
  der ältere Versuch vor dem neueren.
* Den genauen Startzeitpunkt eines Versuchs sieht man, wenn man seine Zeile anklickt (siehe
  [Aktionen eines Versuchs](#aktionen-eines-versuchs)). Start- und Stopzeit aller Versuche stehen auch im
  [Testprotokoll](#testprotokoll).

## Ergebnis einer Frage

Ein Klick auf eine Ergebniszelle öffnet die Frage mit den Eingaben des Schülers:

![Ergebnis einer Frage](ergebnis-detaildialog.png)

* Oben links stehen Name, Frage, Beispielnummer des Schülers (dieselbe Nummer, die der Schüler sieht) und Datensatz, rechts daneben die erreichten Punkte und die
  Beurteilung.
* Für jede Teilfrage (**Q0, Q1, …**) sind die möglichen und die erreichten Punkte angegeben. Die erreichten Punkte können
  überschrieben werden; die Summe wird automatisch mitgerechnet. Damit gilt die Frage als vom Lehrer beurteilt.
* **Individuelles Feedback** – Rückmeldung an den Schüler zu dieser Frage.
* Darunter wird die Frage mit den Eingaben des Schülers und den richtigen Ergebnissen angezeigt.

Die Symbole unter dem Feedback:

* **Diskette** – Änderungen übernehmen
* **Daumen hoch** – Frage neu automatisch beurteilen; ist die Frage vom Lehrer beurteilt (gelber Daumen), wird diese
  Beurteilung dabei aufgehoben
* **Pfeil links / rechts** – vorige / nächste Frage desselben Schülers
* **Pfeil unten / oben** – nächster / voriger Schüler bei derselben Frage
* **Stift** – Angabewerte (Datensatz) des Beispiels bearbeiten
* **Büroklammer** – Feedback-Datei des Lehrers hochladen
* **Liste** – alle gespeicherten Antworten des Schülers zu dieser Frage anzeigen
* **Werkzeug** – Frage im Editor bearbeiten, zB. wenn die Frage fehlerhaft ist. Je nach Einstellung der Schule
  ([BIBLIOTHEK_NEU](../../Administration/Docker/LeTToEnvironment/index.md#app-konfiguration)) öffnet sich die Aktivität in
  der [Bibliothek](../../Bibliothek/Aktivitaeten/index.md#fragen-der-aktivität) mit der Frage im Editor oder die Frage in
  der alten Oberfläche (main). Dasselbe gilt für die Fragen mit dem Werkzeug-Symbol im Dialog der Spaltenüberschrift.

## Testprotokoll

Das Testprotokoll wird in der **Statistik** (Diagramm-Symbol in der Symbolleiste) über den Button **Protokoll** angezeigt.

![Testprotokoll](ergebnis-protokoll.png)

Oben stehen der Name der Aktivität, die Anzahl der Kandidaten und die Testfragen, darunter für jeden Teilnehmer Note,
Prozentwert, Start- und Stopzeit und die protokollierten Ereignisse:

* **F**: Zeitstempel, an dem der Schüler die Aktivität (zB. nach einer Unterbrechung) fortgesetzt hat
* **E**: Zeitstempel, an dem der Schüler die Ergebnisse abgerufen hat
* **O**: Zeitstempel, an dem der Lehrer die Aktivität nach einem Fokusverlust wieder geöffnet hat
* **X**: Zeitstempel eines Fokusverlusts

## Ergebnisse einer Befragung

siehe [Anonyme Befragung](../AnonymeBefragung/index.md)
