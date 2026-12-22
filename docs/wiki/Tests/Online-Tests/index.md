# Online-Aktivitäten
Unter Aktivitäten (Tests) oder Online-Tests versteht man in LeTTo jedwede mögliche elektronische 
Aufgabenstellung, die auch teilweise automatisch von System korrigierbar ist. 
**Aktivitäten/Tests** im Sprachgebrauch von LeTTo umfassen also nicht nur Tests im herkömmlichen Sinn, 
sondern alle möglichen Beurteilungsformen wie Hausübungen, Mitarbeitskontrollen, Schularbeiten, 
Rechenübungen etc.
Online-Aktivitäten werden normalerweise für eine ganze Klasse zur Verfügung gestellt. 
Je nach Art und Konfiguration zeigen diese Onlne-Aktivitäten unterschiedliches Verhalten.

Der Ablauf Schritt für Schritt: [Test anlegen](../Testanlegen/index.md) →
[Fragen hinzufügen](../BeispielezuTesthinzufügen/index.md) → [Test ausführen](../Testausführen/index.md) →
[Test beenden](../Testbeenden/index.md) → [Test beurteilen](../Testbeurteilen/index.md).

### Navigation in einer Aktivität für Lehrer
Ist eine Aktivität geöffnet (über die Seite des Gegenstandes, das [Dashboard](../../Schueler/Dashboard/index.md) oder
**Zuletzt verwendet**), zeigt das Menü der App links unter dem Namen der Aktivität:
* **Ergebnisse**: [Anzeige aller Schülerergebnisse zu dieser Aktivität](../Test-Ergebnisse/index.md), dort auch das
  [Beenden](../Testbeenden/index.md) der Aktivität
* **Einstellungen**: [Aktivitäts-Einstellungen](#aktivitäts-einstellungen) im Dialog
  [Aktivität bearbeiten](../../Beurteilungen/Katalog/OnlineAktivitaet/index.md)
* **Fragen bearbeiten**: die [Fragen der Aktivität](../../Bibliothek/Aktivitaeten/index.md#fragen-der-aktivität) in der Bibliothek

![Menü und Seite einer geöffneten Aktivität](../Testausführen/aktivitaet-start.png)

Die Seite der Aktivität selbst zeigt für Lehrer den Start eines eigenen Versuchs, die Ergebnisse und den Stopp-Knopf, siehe
[Starten einer Aktivität](../../Schueler/AktivitaetStart/index.md#ansicht-des-lehrers).

### Aktivitäts-Einstellungen ###
![img_2.png](img_2.png)<br>
Unter dem Begriff Aktivität (früher Test) wird im Folgenden jede Online-Aktivität verstanden - also nicht nur 
ein Test an sich, sondern auch alle anderen Arten von Aufgabenstellungen wie SMÜ, HÜ etc.
![Einstellungen einer Aktivität](../Testanlegen/aktivitaet-einstellungen.png)

#### Art der Aktivität
Mit der Art der Aktivität wird das Verhalten zur Laufzeit des Tests festgelegt.
Folgende Modis sind normalerweise möglich:
* Hausübung
* Test
* Rechenübung
* Stundenwiederholung
* Schularbeit
* ...

Bei Hausübungen und bei Rechenübungen ist die Kontrolle von Beispielen während der Testausführung möglich, 
um die Schüler zum korrekten Ergebnis hinzuführen.

**Tipp:** Bei Rechenübungen sieht der Lehrer nach kurzer Zeit, welche Schüler noch intensiveren Betreuungsbedarf haben, 
während die guten Schüler selbständig arbeiten können.

Bei allen andern Testmodis gibt es während der Testausführung keine Rückmeldungen vom System. 
Die unterschiedlichen Modis sind deshalb verfügbar, um über die [Beurteilungskonfiguration](../../Konfiguration/Beurteilung/index.md) die 
unterschiedlichen Kategorien an Arbeiten unterschiedlich gewichten und beurteilen zu können. 
Siehe auch [Beurteilungskatalog](../../Beurteilungen/Katalog/index.md).

Die unterschiedlichen Modis sind von Administrator für die ganze Schule definierbar!

####  Aktivitäts-Bezeichnung, Datum 
Legt den Namen der Online-Aufgabenstellung und das Ausführungsdatum fest. Auf der [Seite des Gegenstandes](../Schuljahr_neu/index.md) wird immer die Kombination aus Bezeichnung und Datum angezeigt. 
Der Systemvorschlag für den Namen kann geändert oder überschrieben werden.

#### Gewichtung 
Definition, wie stark diese Aktivität in die Gesamtbeurteilung eingehen soll.

#### Sichtbarkeit
Die Sichtbarkeit legt fest, ob der Test für SchülerInnen auf der [Seite des Gegenstandes](../Schuljahr_neu/index.md) und im Dashboard verfügbar und sichtbar ist. 
Bei Änderung der Testart wird bei Test, Schularbeit, Stundenwiederholung die Sichtbarkeit automatisch 
auf unsichtbar gesetzt.

#### Fragen mischen
Beim Start einer Aktivität werden die Beispiele des Schülers in zufälliger Reihenfolge angeordnet.

#### Antworten mischen
Beim Muliple-Choice-Fragen, Zuordnungsfragen und Single-Choice-Fragen werden die Antworten 
bei jedem Aufruf der Frage in zufälliger Reihenfolge angeordnet.

#### Fragenreihenfolge fixieren
Die Fragen müssen in der vom Lehrer definierten Reihenfolge abgearbeitet werden. Ein Zurückwechseln auf eine bereits
beantwortete Frage ist nicht mehr möglich.

#### Anzahl an Gruppen
Über die Anzahl an Gruppen legen Sie fest, wieviele Gruppen ein Test haben soll. Auf der Seite [Fragen der Aktivität](../../Bibliothek/Aktivitaeten/index.md#fragen-der-aktivität) in der Bibliothek stehen die Gruppen dann als Reiter, dort werden die Beispiele je Gruppe festgelegt.
**Achtung:** Wenn Sie die Gruppenanzahl verkleinern, dann gehen die Beispiele in gelöschten Gruppen verloren!

#### Abbruch Fokusverlust
Ist diese Option aktiviert, schließt sich ein gestarteter Test, sobald aus dem Browserfenster geklickt wird. 
Das bedeutet, es wird das Suchen in parallel geöffneten Dokumenten unterbunden. 
Abermaliges Öffnenen des Tests für SchülerInnen ist durch das Lehrpersonal möglich. 
Dazu muss in der Ergebisansicht der laufenden Aktivität der entsprechende Schülertest wieder geöffnet werden.

#### Fokusverlust bei Size-Änderung
Diese Option bietet die gleiche Funktionalität wie die oben beschriebene (Abbruch bei Fokusverlust) 
und schaltet das Browserfenster bei Aktivitätsbeginn zusätzlich in den Vollbildmodus. 
Funktioniert derzeit nicht bei mobilen Endgeräten, sondern nur bei Desktop-PCs. 
Wird die Fenstergröße verändert, wird die Aktivität unmittelbar beendet.

#### OnRamp
Mit dieser Option müssen die Fragen, in der vom Lehrer definierten Reihenfolge beantwortet werden. 
Die zweite Frage wird erst freigeschaltet, wenn die erste Frage von den SchülerInnen korrekt beantwortet worden ist. 

**Tipp**: Es ist möglich, den Lehrpfad vozugeben.<br>
**Tipp**: Spielemodus: Jede Frage entspricht einem Spiele-Level.

Die Fragen müssen didaktisch von der leichtesten bis zur schwierigsten Frage vom Lehrpersonal 
bei Testerstellung gereiht werden. Wir empfehlen einen **Didaktischen Faden** bereits bei der 
Fragennamendefinition zu berücksichtigen. LeTTo erlaubt bei der Fragenerstellung die Fragen 
alphabetisch (nummerisch) zu ordnen. Die Ordnung entspricht dann gleich der didaktischen Ordnung (=Schwierigkeitsgrad).

#### Punkteabzug bei fehlerhafter Eingabe
Für jeden fehlerhaften Versuch werden Punkte abgezogen. Der Abzug wird in der Frage selbst unter der Einstellung Penalty festgelegt.
<br>![500px-ClipCapIt-210107-140259.PNG](500px-ClipCapIt-210107-140259.PNG)<br>
**Tipp**: Mit dieser Option wird die Schülerstrategie "Probieren bis richtig" unterbunden.


#### Info zur Gruppierung - Gruppierung von Aktivitäten
Über eine Gruppierung können mehrere Aktivitäten zu einer Gruppe zusammengefasst werden, 
wobei immer nur der beste, der erste oder der letzte Versuch im [Katalog](../../Beurteilungen/Katalog/index.md) aufscheint und bewertet wird. 
Anwendung der Gruppierung zB. bei Nachtests, Nachschularbeiten oder Prüfungen, die nach einer Abwesenheit
für den versäumten Test durchgeführt werden.
Im Dialog ***Gruppierungseigenschaften*** (![img_3.png](img_3.png)) können Sie festlegen, 
wie die Gruppierung durchgeführt werden soll. Weiters sehen Sie, welche Aktivitäten zu einer Gruppe zusammengefasst sind.
<br>![img_4.png](img_4.png)<br>
Über die nebenstehende Auswahlliste können Sie eine Aktivität zur Gruppierung von Aktivitäten hinzufügen.
Der erste Eintrag **Keine Gruppierung** (oder die Auswahl der Aktivität selbst) nimmt die Aktivität wieder aus ihrer
Gruppe. Bleibt in der Gruppe nur eine Aktivität übrig, ist auch diese nicht mehr gruppiert.

#### Feedback
Dieser Auswahl ist im Moment noch nicht aktiviert!

#### Bereiche
Es können Bereiche eines Tests definiert werden. Bspw. ist die Englisch-sRDP in mehrere Bereiche gegliedert. 
<br>![img_6.png](img_6.png)<br>
Diese Bereiche erlauben einen Test als einzelnen Test zu verwalten und durchzuführen. Die Testauswertung erfolgt seitens von LeTTo seperat für die einzelnen definierten Bereiche.
<br>![100px-ClipCapIt-210107-174037.PNG](100px-ClipCapIt-210107-174037.PNG)<br>

#### Passwort
Sie können den Start einer Aktivität über ein Passwort schützen. Ist hier ein Passwort eingetragen, 
dann muss der Schüler vor dem Starten das korrekte Passwort kennen!

#### Keine Ergebnisse anzeigen
Mit dieser Option kann unterbunden werden, dass nach Abgabe der Aktivität dem Schüler eine Note angezeigt wird.
Dies kann dann sinnvoll sein, wenn in der Aktivität Freitextfragen verwendet wurden, die noch später korrigiert werden müssen.

Die Noten werden erst nach Beendigung des Tests (Stop-Checkbox mit Datum ist gesetzt!) den Schülern angezeigt.

#### IP-Bereich:
Sie können hier festlegen, von welchen IP-Adressen auf die Aktivität zugegriffen werden kann.
Die IP-Bereiche werden durch Strichpunkte getrennt.

Bsp: 10.32.0.1-10.39.255.24;172.16.0.1-172.32.255.254

Damit dies für Räume vordefiniert festgelegt werden kann, muss der Administrator die IP-Ranges in der Systemkonfiguration festlegen.
Dann ist dann die Auswahl der IP-Ranges per Dialog und Checkbox möglich!
<br>![img_5.png](img_5.png)<br>

#### Zeitbegrenzung
Mit Start und Stop können Sie festlegen, wann der Test verfügbar sein soll. Werden beide Optionen (Start und Stop) aktiviert, dann ist der Test für die Schüler nur in diesem Zeitintervall sichtbar/verfügbar und kann somit nur in diesem Zeitintervall gestartet werden. 

**Achtung:** Nur wenn die Checkboxen gesetzt sind, ist die Zeitbegrenzung aktiv!

Mit **Begrenzung in Minuten** legen Sie fest, wie lange ein Testversuch maximal dauern darf. Der Schüler sieht bei Aktivierung der Zeitbegrenzung die noch zur Verfügung stehenden Arbeitszeit. Der Test schließt automatisch nach Ablauf der Zeit. 

**Achtung:** Die Zeitbegrenzung führt bei vielen Schülern zu einem vermeidbaren, erhöhten Stresslevel.

<!--
[//]: # ()
[//]: # (#### Sonstige Einstellungen)

[//]: # (Das Beurteilungsschema kann aus einer Liste von verfügbaren Voreinstellungen ausgewählt werden. Im Sinne der Einheitlichkeit können diese Beurteilungsschemen nur vom Administrator festgelegt werden.)

[//]: # ()
[//]: # (#### Einheiteneinstellungen)

[//]: # ()
[//]: # (Abzug: Legt fest, wieviele Prozent bei einer fehlerhaften Einheit abgezogen werden. )

[//]: # ()
[//]: # (Globale Einheitenkonfiguration: Es werden nicht die Testeinstellungen, sondern der global definierte Umgang mit Einheiten verwendet.)
-->

### Test durchführen ###
Wie ein Test freigegeben, gestartet, bearbeitet und abgegeben wird, beschreibt [Test ausführen](../Testausführen/index.md);
die Sicht der Schüler steht unter [Starten einer Aktivität](../../Schueler/AktivitaetStart/index.md) und
[Gesicherter Modus](../../Schueler/GesicherterModus/index.md).

Beim Starten eines Versuchs werden die Zahlenwerte aller [Variablen](../../Berechnungen/Datensätze/index.md) von
Berechnungsbeispielen festgelegt. **Achtung:** Diese Zahlenwerte können NICHT mehr geändert werden, da sonst die
Schülerergebnisse nicht mehr zur Angabe passen würden. Fehler in Beispielen, die erst in einem gestarteten Test bemerkt
werden, können geändert werden (vor allem math. Fehler), außer Fehlern in der Datensatz-Definition!

#### Test nicht verfügbar ####
In den [Aktivitäts-Einstellungen](#aktivitäts-einstellungen) kann festgelegt werden, zu welchen Zeitpunkten ein Test ausgeführt werden darf. Ist das Öffnen eines bereits begonnenen Testversuchs nicht mehr erlaubt, dann erscheint am Bildschirm folgende Meldung:
<br>
![img.png](img.png)<br>
Angezeigt wird auch der Zeitraum, in dem die Testbearbeitung erlaubt war.

#### Testfragen ####
Oben stehen die Nummern aller Fragen des Versuchs; jede Frage kann durch Klick auf ihre Nummer angezeigt werden, die
Eingaben werden dabei gespeichert. Je nach Art der Aktivität sind Testfragen während der Ausführung kontrollierbar oder
nicht: Im Modus **Test** gibt es nur **Speichern** bzw. **Nächste Frage**, bei **Hausübung** oder **Rechenübung**
zusätzlich **Prüfen**, mit dem die Eingabe auf Richtigkeit geprüft wird.

Die Farbe der Fragennummer zeigt den Stand: beantwortet, aber noch nicht geprüft, bzw. nach dem Prüfen falsch
(rot), teilweise richtig (gelb) oder richtig (grün).

#### Test beenden
Mit **Aktivität beenden** unten in der Frage erscheint die **Testabgabe – Fragenübersicht** mit dem Status jeder Frage
(**Beantwortet** / **Nicht beantwortet**). Mit **Öffnen** kann man zu einer vergessenen Frage zurückkehren,
**Aktivität abgeben** gibt den Versuch endgültig ab – es sind dann keine Änderungen mehr möglich.

## Aktivitäts-Ergebnisse
### Ergebnisse für Schüler
Nach Abgabe der Aktivität bekommt der Schüler eine Rückmeldung, abhängig vom Status des Tests:
* In den Testeinstellungen kann konfiguriert sein, dass der Schüler keine Rückmeldung bekommt, sondern erst nach dem Schließen der Aktivität durch den Lehrer
* Der Standardfall ist, dass der Schüler ein Gesamtergebnis angezeigt bekommt, wie in untenstehender Abbildung:<br>
![img_1.png](img_1.png)<br>
* Bis zum Freigeben der Aktivität durch den Lehrer durch [Test beenden](#test-beenden) werden dem Schüler keine Ergebnisse angezeigt.
* War jedoch während der Laufzeit der ***Prüfen-Button*** verfügbar, dann sieht der Schüler die eingebenen Werte (aber keine korrekten Lösungen), andernfalls hat der Schüler keinen Zugriff auf die Testfragen, bis die Aktivität beendet wurde. 

### Ergebnisse für Lehrer
Siehe [Test-Ergebnisse](../Test-Ergebnisse/index.md)

### Zentrales Beenden
Der Lehrer beendet eine Aktivität mit dem **Stopp**-Knopf in den [Test-Ergebnissen](../Test-Ergebnisse/index.md#aktivität-beenden).
Dabei werden alle offenen Versuche geschlossen und beurteilt, und die Schüler sehen ihre Ergebnisse mit den Lösungen.
Eingaben, die Schüler im Moment des Beendens noch nicht gespeichert haben, gehen verloren – daher bitte nur nach
vorheriger Ankündigung beenden.

Mit der Checkbox **Auch nicht gestartete Versuche (negativ) beurteilen** werden für alle Schüler negative Noten eingetragen, die gar keinen Testversuch gestartet haben. Diese Option darf nicht bei Tests oder Stundenwiederholungen verwendet werden, sondern dient vor allem zur negativen Beurteilung von nicht gemachten Hausübungen oder Rechenübungen.

Details: [Test beenden](../Testbeenden/index.md).
