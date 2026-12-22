# Online-Aktivitäten
Unter **Online-Aktivitäten** (kurz Aktivitäten, früher „Online-Tests“) versteht man in LeTTo jede elektronische
Aufgabenstellung, die auch teilweise automatisch vom System korrigiert werden kann. Aktivitäten umfassen also nicht nur
Tests im herkömmlichen Sinn, sondern alle Beurteilungsformen wie Hausübungen, Mitarbeitskontrollen, Schularbeiten,
Rechenübungen usw. Online-Aktivitäten werden normalerweise für eine ganze Klasse zur Verfügung gestellt. Je nach Art und
Einstellungen zeigen sie unterschiedliches Verhalten.

Der Ablauf Schritt für Schritt: [Aktivität anlegen](../Testanlegen/index.md) →
[Fragen hinzufügen](../BeispielezuTesthinzufügen/index.md) → [Aktivität durchführen](../Testausführen/index.md) →
[Aktivität beenden](../Testbeenden/index.md) → [Aktivität beurteilen](../Testbeurteilen/index.md).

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
Die Einstellungen werden im Dialog **Aktivität bearbeiten** festgelegt – beim [Anlegen](../Testanlegen/index.md) und
später über **Einstellungen** im Menü der Aktivität, das Zahnrad auf der Seite des Gegenstandes oder im Dialog
[Aktivität bearbeiten](../../Bibliothek/Aktivitaeten/index.md#aktivität-bearbeiten) der Bibliothek. Alle Felder des
Dialogs sind auch unter [Dialog „Aktivität bearbeiten“](../../Beurteilungen/Katalog/OnlineAktivitaet/index.md) beschrieben.

![Einstellungen einer Aktivität](../Testanlegen/aktivitaet-einstellungen.png)

#### Art der Aktivität
Mit der Art der Aktivität wird das Verhalten während der Durchführung festgelegt.
Folgende Arten sind normalerweise möglich:
* Hausübung
* Test
* Rechenübung
* Stundenwiederholung
* Schularbeit
* ...

Bei Hausübungen und Rechenübungen können die Schüler ihre Eingaben während der Aktivität prüfen, um zum korrekten
Ergebnis hingeführt zu werden.

**Tipp:** Bei Rechenübungen sieht der Lehrer nach kurzer Zeit, welche Schüler noch intensiveren Betreuungsbedarf haben,
während die guten Schüler selbständig arbeiten können.

Bei allen anderen Arten gibt es während der Aktivität keine Rückmeldungen vom System.
Die unterschiedlichen Arten gibt es, damit über die [Beurteilungskonfiguration](../../Konfiguration/Beurteilung/index.md) die
unterschiedlichen Kategorien von Arbeiten unterschiedlich gewichtet und beurteilt werden können.
Siehe auch [Beurteilungskatalog](../../Beurteilungen/Katalog/index.md).

Die Arten sind vom Administrator für die ganze Schule definierbar. Mit **Als Voreinstellung für „…“ speichern** werden
die aktuellen Einstellungen als Vorgabe für alle neuen Aktivitäten dieser Art gespeichert.

####  Aktivitäts-Bezeichnung, Datum
Legt den Namen der Aktivität und das Datum fest. Auf der [Seite des Gegenstandes](../Schuljahr_neu/index.md) wird die
Bezeichnung angezeigt.

#### Gewichtung
Definition, wie stark diese Aktivität in die Gesamtbeurteilung eingehen soll.

#### Sichtbarkeit
Die Sichtbarkeit (**Sichtbar für Schüler**) legt fest, ob die Aktivität für die Schüler auf der
[Seite des Gegenstandes](../Schuljahr_neu/index.md) und im Dashboard verfügbar und sichtbar ist.
Bei Änderung der Art auf Test, Schularbeit oder Stundenwiederholung wird die Sichtbarkeit automatisch auf unsichtbar
gesetzt.

#### Fragen mischen
Beim Start einer Aktivität werden die Beispiele des Schülers in zufälliger Reihenfolge angeordnet.

#### Antworten mischen
Bei Multiple-Choice-, Zuordnungs- und Single-Choice-Fragen werden die Antworten bei jedem Aufruf der Frage in
zufälliger Reihenfolge angeordnet.

#### Fragenreihenfolge fixieren
Die Fragen müssen in der vom Lehrer definierten Reihenfolge abgearbeitet werden. Ein Zurückwechseln auf eine bereits
beantwortete Frage ist nicht mehr möglich.

#### Anzahl an Gruppen
Über die Anzahl an Gruppen legen Sie fest, wie viele Gruppen eine Aktivität haben soll. Auf der Seite
[Fragen der Aktivität](../../Bibliothek/Aktivitaeten/index.md#fragen-der-aktivität) in der Bibliothek stehen die Gruppen
dann als Reiter, dort werden die Beispiele je Gruppe festgelegt.
**Achtung:** Wenn Sie die Gruppenanzahl verkleinern, dann gehen die Beispiele in gelöschten Gruppen verloren!

#### Fokusverlust führt zum Abbruch
Ist diese Option aktiviert, wird ein gestarteter Versuch unterbrochen, sobald der Schüler das Browserfenster verlässt.
Damit wird das Suchen in parallel geöffneten Dokumenten unterbunden. Der Lehrer kann den Versuch in den
[Ergebnissen](../Test-Ergebnisse/index.md#aktionen-eines-versuchs) der Aktivität wieder öffnen (Schloss).

#### Mauszeiger einschränken (Pointer-Lock)
Zusätzlich zum Fokusverlust wird der Mauszeiger auf das Fenster der Aktivität beschränkt, siehe
[Gesicherter Modus](../../Schueler/GesicherterModus/index.md).

#### Nur im Safe Exam Browser (SEB)
Die Aktivität kann nur im Safe Exam Browser gestartet werden.

#### OnRamp-Modus
Mit dieser Option müssen die Fragen in der vom Lehrer definierten Reihenfolge beantwortet werden.
Die zweite Frage wird erst freigeschaltet, wenn die erste Frage von den Schülern korrekt beantwortet worden ist.

**Tipp**: Es ist möglich, den Lernpfad vorzugeben.<br>
**Tipp**: Spielemodus: Jede Frage entspricht einem Spiele-Level.

Die Fragen müssen didaktisch von der leichtesten bis zur schwierigsten Frage gereiht werden. Wir empfehlen, einen
**didaktischen Faden** bereits bei der Benennung der Fragen zu berücksichtigen: Werden die Fragen alphabetisch
(nummerisch) geordnet, entspricht die Ordnung gleich der didaktischen Ordnung (= Schwierigkeitsgrad).

#### Punkteabzug bei falscher Eingabe
Für jeden fehlerhaften Prüfversuch werden Punkte abgezogen. Wie viel abgezogen wird, wird in der Frage selbst im
[Editor](../../Bibliothek/Editor/index.md) im Feld **Penalty** festgelegt (1):

![Feld Penalty im Editor](penalty.png)

**Tipp**: Mit dieser Option wird die Schülerstrategie „Probieren bis richtig“ unterbunden.

#### Taschenrechner und PDF für Schüler
**Taschenrechner** blendet in der Aktivität den Taschenrechner der App ein. **PDF für Student druckbar** legt fest, ob
die Schüler die Aktivität als PDF ausgeben dürfen.

#### Erweiterte Einstellungen

![Erweiterte Einstellungen einer Aktivität](erweiterte-einstellungen.png)

1. **Gruppierungseigenschaften** – siehe [Info zur Gruppierung](#info-zur-gruppierung---gruppierung-von-aktivitäten)
2. **Info zur Gruppierung** – Aktivität, mit der diese Aktivität gruppiert wird
3. **Bereiche** – siehe [Bereiche](#bereiche)
4. **IP-Bereich** auswählen – siehe [IP-Bereich](#ip-bereich)
5. **Zeitbegrenzung** – siehe [Zeitbegrenzung](#zeitbegrenzung)

#### Info zur Gruppierung - Gruppierung von Aktivitäten
Über eine Gruppierung können mehrere Aktivitäten zu einer Gruppe zusammengefasst werden,
wobei immer nur der beste, der erste oder der letzte Versuch im [Katalog](../../Beurteilungen/Katalog/index.md) aufscheint und bewertet wird.
Anwendung der Gruppierung zB. bei Nachtests, Nachschularbeiten oder Prüfungen, die nach einer Abwesenheit
für eine versäumte Aktivität durchgeführt werden.

In der Auswahlliste **Info zur Gruppierung** (2) wird die Aktivität gewählt, mit der diese Aktivität gruppiert wird.
Der erste Eintrag **Keine Gruppierung** (oder die Auswahl der Aktivität selbst) nimmt die Aktivität wieder aus ihrer
Gruppe. Bleibt in der Gruppe nur eine Aktivität übrig, ist auch diese nicht mehr gruppiert.

Der Knopf links davon (1) öffnet die **Gruppierungseigenschaften**: Dort steht, welche Aktivitäten zur Gruppe gehören,
und unter **Bewertungsmodus** wird festgelegt, welcher Versuch zählt (zB. **Bester Versuch**).

![Gruppierungseigenschaften](gruppierung-dialog.png)

#### Feedback
Art der automatischen Rückmeldung an die Schüler; **Kein Feedback** bedeutet, dass die Schüler keine automatisierte
Ergebnisrückmeldung über die Feedbackfunktion erhalten.

#### Bereiche
Eine Aktivität kann in Bereiche gegliedert werden, zB. die Englisch-sRDP in Reading, Listening und Writing. Jeder Bereich
wird wie eine eigene Aktivität verwaltet und durchgeführt, die Auswertung erfolgt getrennt für die einzelnen Bereiche.
Auf der Seite [Fragen der Aktivität](../../Bibliothek/Aktivitaeten/index.md#fragen-der-aktivität) stehen die Bereiche als
Reiter.

![Auswahl der Bereiche](bereiche.png)

#### Passwort
Sie können den Start einer Aktivität über ein Passwort schützen. Ist hier ein Passwort eingetragen,
dann muss der Schüler vor dem Starten das korrekte Passwort kennen!

#### Keine Beurteilung anzeigen
Mit dieser Option wird unterbunden, dass dem Schüler nach der Abgabe der Aktivität eine Note angezeigt wird.
Das ist sinnvoll, wenn in der Aktivität Freitextfragen verwendet wurden, die noch später korrigiert werden müssen.

Die Noten werden den Schülern erst nach dem [Beenden](../Testbeenden/index.md) der Aktivität angezeigt.

#### IP-Bereich
Sie können festlegen, von welchen IP-Adressen auf die Aktivität zugegriffen werden kann.
Die IP-Bereiche werden durch Strichpunkte getrennt, zB.

`10.32.0.1-10.39.255.24;172.16.0.1-172.32.255.254`

Damit Bereiche für Räume vordefiniert werden können, legt der Administrator die IP-Bereiche in der Systemkonfiguration
fest. Dann werden sie mit dem Zahnrad neben dem Feld per Häkchen ausgewählt (siehe auch [IP-Einschränkung](../IP-Einschränkung/index.md)):

![Auswahl eines IP-Bereichs](ip-bereich.png)

#### Zeitbegrenzung
Mit **Startzeit** und **Stopzeit** legen Sie fest, wann die Aktivität verfügbar sein soll. Werden beide Optionen
aktiviert, ist die Aktivität für die Schüler nur in diesem Zeitintervall verfügbar und kann nur in diesem Zeitintervall
gestartet werden.

**Achtung:** Nur wenn die Kästchen gesetzt sind, ist die Zeitbegrenzung aktiv!

Mit **Begrenzung (Dauer in [min])** legen Sie fest, wie lange ein Versuch maximal dauern darf. Der Schüler sieht bei
aktivierter Zeitbegrenzung die noch zur Verfügung stehende Arbeitszeit. Der Versuch wird nach Ablauf der Zeit
automatisch abgeschlossen. Während der Aktivität kann der Lehrer die Arbeitszeit in den
[Ergebnissen](../Test-Ergebnisse/index.md#symbolleiste) verlängern.

**Achtung:** Die Zeitbegrenzung führt bei vielen Schülern zu einem vermeidbaren, erhöhten Stresslevel.

### Aktivität durchführen ###
Wie eine Aktivität freigegeben, gestartet, bearbeitet und abgegeben wird, beschreibt
[Aktivität durchführen](../Testausführen/index.md); die Sicht der Schüler steht unter
[Starten einer Aktivität](../../Schueler/AktivitaetStart/index.md) und [Gesicherter Modus](../../Schueler/GesicherterModus/index.md).

Beim Starten eines Versuchs werden die Zahlenwerte aller [Variablen](../../Berechnungen/Datensätze/index.md) von
Berechnungsbeispielen festgelegt. **Achtung:** Diese Zahlenwerte können NICHT mehr geändert werden, da sonst die
Schülerergebnisse nicht mehr zur Angabe passen würden. Fehler in Beispielen, die erst in einer gestarteten Aktivität
bemerkt werden, können geändert werden (vor allem math. Fehler), außer Fehlern in der Datensatz-Definition!

#### Aktivität nicht verfügbar ####
In den [Aktivitäts-Einstellungen](#zeitbegrenzung) kann festgelegt werden, zu welchen Zeitpunkten eine Aktivität
durchgeführt werden darf. Ist das Öffnen eines bereits begonnenen Versuchs nicht mehr erlaubt, zeigt die App einen
Hinweis mit dem Zeitraum, in dem die Bearbeitung erlaubt war.

#### Fragen der Aktivität ####
Oben stehen die Nummern aller Fragen des Versuchs; jede Frage kann durch Klick auf ihre Nummer angezeigt werden, die
Eingaben werden dabei gespeichert. Je nach Art der Aktivität sind die Fragen während der Durchführung kontrollierbar oder
nicht: Bei der Art **Test** gibt es nur **Speichern** bzw. **Nächste Frage**, bei **Hausübung** oder **Rechenübung**
zusätzlich **Prüfen**, mit dem die Eingabe auf Richtigkeit geprüft wird.

![Eine Frage während der Aktivität](../Testausführen/test-frage.png)

Die Farbe der Fragennummer zeigt den Stand: beantwortet, aber noch nicht geprüft (grau), bzw. nach dem Prüfen falsch
(rot), teilweise richtig (gelb) oder richtig (grün).

#### Aktivität abgeben
Mit **Aktivität beenden** unten in der Frage erscheint die **Testabgabe – Fragenübersicht** mit dem Status jeder Frage
(**Beantwortet** / **Nicht beantwortet**). Mit **Öffnen** kann man zu einer vergessenen Frage zurückkehren,
**Aktivität abgeben** gibt den Versuch endgültig ab – es sind dann keine Änderungen mehr möglich.

## Aktivitäts-Ergebnisse
### Ergebnisse für Schüler
Nach Abgabe der Aktivität bekommt der Schüler eine Rückmeldung, abhängig vom Status der Aktivität:
* Der Standardfall ist, dass der Schüler das Gesamtergebnis mit Punkten, Prozent und Note sieht:

  ![Ergebnis nach der Abgabe](ergebnis-schueler.png)
* In den Einstellungen kann mit **Keine Beurteilung anzeigen** festgelegt sein, dass der Schüler die Note erst nach dem
  [Beenden](../Testbeenden/index.md) der Aktivität durch den Lehrer sieht.
* Die richtigen Lösungen sieht der Schüler erst, wenn der Lehrer die Aktivität beendet hat. Bis dahin kann er mit
  **Zu den Testfragen** seine eigenen Eingaben ansehen (ohne Änderungsmöglichkeit), sofern während der Aktivität
  **Prüfen** verfügbar war.

### Ergebnisse für Lehrer
Siehe [Test-Ergebnisse](../Test-Ergebnisse/index.md) und [Aktivität beurteilen](../Testbeurteilen/index.md).

### Zentrales Beenden
Der Lehrer beendet eine Aktivität mit dem **Stopp**-Knopf in den [Test-Ergebnissen](../Test-Ergebnisse/index.md#aktivität-beenden).
Dabei werden alle offenen Versuche geschlossen und beurteilt, und die Schüler sehen ihre Ergebnisse mit den Lösungen.
Eingaben, die Schüler im Moment des Beendens noch nicht gespeichert haben, gehen verloren – daher bitte nur nach
vorheriger Ankündigung beenden.

Mit der Checkbox **Auch nicht gestartete Versuche (negativ) beurteilen** werden für alle Schüler negative Noten
eingetragen, die gar keinen Versuch gestartet haben. Diese Option darf nicht bei Tests oder Stundenwiederholungen
verwendet werden, sondern dient vor allem zur negativen Beurteilung von nicht gemachten Hausübungen oder Rechenübungen.

Details: [Aktivität beenden](../Testbeenden/index.md).
