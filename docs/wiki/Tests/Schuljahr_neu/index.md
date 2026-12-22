# Schuljahr / Gegenstand / Ordner


Diese Ansicht bietet eine Übersicht über alle für diese Klasse bereitgestellten Lernmaterialien (Aktivitäten), 
ähnlich einem Kurs in MOODLE.

Je nach Auswahl werden die Daten für ein Schuljahr, einen Gegenstand eines Lehrers oder der Inhalt eines Ordners angezeigt.
<br><img src="schuljahr.png" style="max-width:700px;width:100%">

Diese Ansicht ist die Standard-Ansicht für Schüler. 
Aufruf dieser Seite über das [Menü](../../Schueler/MenueSchueler/index.md) auf der linken Seite.

Für jeden Gegenstand gint es einen eigenen Reiter:<br>
![img.png](gegenstand.png)<br>
Beim Klick auf die Detail-Ansicht bekommen nur mehr die Information und Aktivitäten für diesen Gegenstand eines bestimmten Lehrers.
Sollten mehrere Lehrer den gleichen Gegenstand unterrichten, dann ginb es pro Lehrer einen eigenen Eintrag.

### Beurteilungen / 1.Semester / 2. Semester
Über diese Links, die immer in der Zeile unterhalb der Gegenstandbezeichnung zu finden sind, kann man den [Katalog](../../Beurteilungen/Katalog-alt/index.md) des jeweiligen Gegenstandes öffnen.

Abhängig vom Lehrplan oder der Schulform (Jahrgangsweise / Semestrierung lt. Nost / ...) wird der Katalog für das ganze Schuljahr oder nur für ein Semester geführt.

Für Schüler sind die Beurteilungen des Lehrers dann sichtbar, wenn in der [Beurteilungskonfiguration](../../Beurteilungen/Beurteilungskonfiguration/index.md) des Lehrers die Freigabe der Anzeige der Noten ausgewählt wurde.

Im Bereich des Headers eines Reiters finden sie rechts (blau markiert) einen Link zu den 
Beurteilungen für diesen Gegenstand. Beim Klick darauf öffnet sich folgender Dialog: <br>
![img.png](img.png) <br>
mit einer Übersicht über alle in diesem Jahr erbrachten Leistungen. 

**Achtung** Die Prozentwerte geben keinen Aufschluss über die spätere Note. 
Diese Übersicht dient nur zur Übersicht über alle erbrachten Leistungen. 

**Wesentlich: Die Note gibt immer der Lehrer!**<br>
![img_1.png](img_1.png)<br>
Zurück zur vorigen Seite kommen Sie immer über den markierten Pfeil in der Titelzeile!

### Aktivitäten
Alle Materialien, die dem Schüler bereitgestellt werden, sind unter dem Begriff Aktivitäten zusammengefasst. Dazu gehören:
* **Link**: Ein normaler Link im Internet
* Verzeichnis / **Ordner**: Ein Verzeichnis, das wieder mehrere andere Elemente/Aktivitäten enthalten kann
* **Aktivität**: Ein Online-Test, der mit dem Testmodul erstellt wurde und für jeden Schüler individuelle Aufgabenstellungen bereitstellt.
* **Projekt**: Ein Projekt, bei dem die Schüler Daten am Server abgeben können.
* **Dokumente**, die dem Schüler bereitgestellt werden.

### Aktivitäten anlegen, kopieren, verschieben und löschen (Lehrer)

In der eigenen Ansicht eines Gegenstandes bzw. Ordners hat jede Karte rechts oben den Knopf **+**:

* **Neue Aktivität**, **Neuer Ordner**, **Link anlegen**, **Dokument hochladen** – an dieser Stelle (im Fach bzw. im
  angezeigten Ordner)
* unter einer Trennlinie **Aktivitätskopie …** – wie im Dialog [Aktivität bearbeiten](../../Bibliothek/Aktivitaeten/index.md)
  der Bibliothek: eine Aktivität (auch aus anderen Schuljahren, Klassen oder Fächern) suchen, auswählen und kopieren;
  die Kopie kommt ans Ende des Fachs bzw. des angezeigten Ordners

**Verschieben per Drag & Drop:** Aktivitäten, Links, Dokumente und Ordner lassen sich mit der Maus ziehen.

* Eine **blaue Linie** mit dem Namen der gezogenen Aktivität zeigt, wo sie eingefügt wird; die Aktivität selbst bleibt
  blass an ihrer alten Stelle, die anderen Zeilen verschieben sich nicht.
* Über der **Mitte eines Ordners** wird der Ordner orange umrandet („… in den Ordner … verschieben“) – die Aktivität
  kommt dann in diesen Ordner. Im oberen bzw. unteren Viertel einer Ordnerzeile wird dagegen davor bzw. danach eingereiht.
* Unten an der Liste erscheint beim Ziehen die Zone **Hier ablegen: ans Ende der Liste**. In einem Ordner gibt es
  zusätzlich **in den übergeordneten Ordner** und **direkt ins Fach**.
* Auch in ein anderes Fach desselben Lehrers (andere Karte der Seite) kann gezogen werden.
* Nach dem Verschieben in einen anderen Ordner bzw. ein anderes Fach zeigt ein Hinweis den Knopf **Rückgängig** – damit
  kommt die Aktivität wieder an ihre alte Stelle.

### Bedienelemente für Lehrer

Im Kopf jeder Karte (Gegenstand bzw. Ordner):

| Knopf | Tooltip | Wirkung |
|---|---|---|
| **+** | Neue Aktivität oder neuen Ordner an dieser Stelle anlegen | Menü mit Neue Aktivität, Neuer Ordner, Link anlegen, Dokument hochladen und Aktivitätskopie (siehe oben) |
| Kurve | Beurteilungen | öffnet den [Beurteilungskatalog](../../Beurteilungen/Katalog/index.md) des Gegenstandes |
| Name der Karte | | öffnet den Gegenstand bzw. – mit dem Pfeil nach oben – die übergeordnete Ebene |

In jeder Zeile einer Aktivität (je nach Art):

| Symbol | Tooltip | Wirkung |
|---|---|---|
| Blatt | Ergebnisse der Aktivität anzeigen | öffnet die [Test-Ergebnisse](../Test-Ergebnisse/index.md) der Aktivität |
| Auge (grün) | Für Schüler sichtbar – Klick verbirgt | die Aktivität ist für Schüler sichtbar; ein Klick blendet sie für Schüler aus |
| Auge durchgestrichen | Für Schüler unsichtbar – Klick macht sichtbar | die Aktivität ist ausgeblendet (Name durchgestrichen); ein Klick macht sie sichtbar |
| Zahnrad | Einstellungen der Aktivität | Dialog [Aktivität bearbeiten](../../Beurteilungen/Katalog/OnlineAktivitaet/index.md) (Name, Zeitraum, Modus, Sicherheit …) |
| Papierkorb | Löschen | löscht nach einer Rückfrage, siehe unten |
| Name | | startet die Aktivität (Lehrer: Vorschau), öffnet den Ordner, Link oder das Dokument |

Die Sichtbarkeit wirkt sofort und wird gespeichert; sie gilt für Aktivitäten, Ordner, Links und Dokumente.

### Alles anzeigen

In der Ansicht einer ganzen Klasse zeigt der Knopf **Alles anzeigen** (Personen-Symbol in der Titelzeile) die Klasse so,
wie die Schüler sie sehen: alle Gegenstände **aller Lehrer** der Klasse mit ihren Aktivitäten. Aktivitäten anderer
Lehrer sind dort nur zu sehen, nicht zu bearbeiten, zu verschieben oder zu löschen. Die Beurteilungen (der Katalog)
anderer Lehrer sind nicht zugänglich – außer für eingetragene Fremdlehrer (siehe
[Klassenzuordnung](../../Konfiguration/Klassenzuordnung/index.md)) und Administratoren.

**Löschen:** Der Papierkorb rechts in der Zeile löscht die Aktivität, den Link, das Dokument bzw. den Ordner (mit
Inhalt) nach einer Rückfrage. Hat eine Online-Aktivität schon Versuche von Schülern, wird zusätzlich nachgefragt, ob die
Versuche mitgelöscht werden sollen.
