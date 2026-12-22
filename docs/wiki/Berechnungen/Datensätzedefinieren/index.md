# Datensätze definieren
Siehe auch [Einführung zu Datensätzen](../Datensätze/index.md) und den [Editor der Bibliothek](../../Bibliothek/Editor/index.md).

Jede Variable, die im Angabetext in geschwungenen Klammern eingesetzt werden kann, wird über einen Datensatz definiert.

### Erstellung aus dem Fragetext
Schreiben Sie im Fragetext des [Editors](../../Bibliothek/Editor/index.md) den Namen der Variable (zB. `R1`) und drücken
Sie unmittelbar danach

* **F2** – die Variable wird in geschwungene Klammern gesetzt (aus `x` wird `{x}`) und der Datensatz in der Tabelle
  **Datensätze** angelegt,
* **F3** – wie F2, zusätzlich wird die Variable als Formel geschrieben (aus `x` wird `$x={x}$`).

Dieselben Funktionen haben die Knöpfe `{x}` und `x=` in der Werkzeugleiste des Fragetexts und das Kontextmenü
(rechte Maustaste) des Fragetexts (**Datensatz einfügen (F2)** bzw. **Datensatz „…“ als Formel (F3)**).

Aus dem Variablennamen wird laut SI-Einheitensystem die entsprechende SI-Einheit zugeordnet. Wertebereiche und Einheiten
können für jeden [Ordner](../../Bibliothek/Ordner/index.md#ordner-bearbeiten) eigens vorgegeben werden
(**Datensätze / Einheiten anpassen**).

### Erstellung und Änderung in der Datensatz-Tabelle
Im Editor stehen alle Datensätze der Frage in der Tabelle **Datensätze** mit drei Spalten:

* **Name** der Variable
* **Bereich** – Definition des Wertebereiches und des Typs der Variable (zB. `I1-10`, `1-100`, `E12:20k-35k`); leer
  bedeutet die Vorgabe
* **EH** – Einheit der Variable; leer bedeutet die Einheit aus dem Formelzeichen

![Tabelle Datensätze im Editor](datensaetze-tabelle.png)

1. **+** – neuer Datensatz (oder **F2** auf einem Wort im Fragetext); daneben **zufällig** (jeder Schüler bekommt einen
   zufälligen Datensatz) und **⋮** mit weiteren Aktionen
2. Spalten **Name**, **Bereich** und **EH**

Die Felder werden direkt in der Tabelle geändert. Die rechte Maustaste auf eine Zeile öffnet das Menü des Datensatzes:

![Menü eines Datensatzes](datensatz-menue.png)

**Alle Werte anzeigen**, **Werte neu würfeln**, **Datensatz umbenennen**, **Datensatz duplizieren**, **Nach oben/unten**,
**Neuer Datensatz**, **Datensatz einfügen …**, **Werte importieren …**,
**Geschichten-Datensatz anlegen …** (unterschiedliche Angabetexte je Datensatz) und **Datensatz löschen**. Nicht mehr verwendete Datensätze entfernt der Knopf
**Überflüssige Datensätze löschen** in der [Werkzeugleiste](../../Bibliothek/Editor/index.md#werkzeugleiste).

#### Datensatz-Import aus einer Datei (Werte importieren)

* Über **Werte importieren …** im Menü der Datensatz-Tabelle kann eine Datei mit vordefinierten Werten importiert werden.
* Die Datei muss im UTF-8 Format vorliegen.
* Jede Zeile der Datei enthält einen Datensatz und ist in drei Spalten durch Doppelpunkt getrennt unterteilt:
  * Name der Variable
  * Werte durch Beistrich getrennt
  * Einheit

Beispieldatei: 
<pre>
x:1,2,3,4,5:A
y:5,4,3,2
</pre>

Liefert die Datensätze:<br>![img_1.png](img_1.png)

Die generierten Datensätze sind bei importierten Werten immer sortiert und werden zyklisch wiederholt. 
Im angegeben Bespiele folgt für den 1. Datensatz(Datensatz 0) folgt somit (x=1A,y=5) für den 2.Datensatz
(x=2A,y=4) und so weiter. Der 5. Datensatz (x=5A,y=5) hat dann den letzten Wert von x und den ersten Wert von y
da die Werteanzahl verschieden ist. Bei einer gleichen Anzahl von Werten wiederholen sich die erzeugten 
Datensätze zyklisch.

### Name der Variablen (Datensatz-Name)

Folgende Namenskonventionen sind für die Variablenbezeichnung einzuhalten:
* Der Namen muss mit einem Buchstaben beginnen.
* Datensätze dürfen keine Sonderzeichen enthalten!
* Erlaubt sind Zeichen, Ziffern und der Unterstrich _

### Definition der Werte

Es gibt zwei Varianten einen Wertebereich zu definieren:

* Nur durch die Angabe eines gültigen Bereiches:  zB.:1-10,E12:1k-10k
* Durch einen Typbezeichner gefolgt von einem gültigen Bereich:   zB.: C:1-10

Folgende Typbezeichner sind möglich:


| Bezeichner                                  | Beschreibung                                                                                                                                                                                                             | Beispiel                       |
|---------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------|
| I:                                          | Ganzzahl (64bit - etwa +-8e18)                                                                                                                                                                                           | I:10-20                        |
| V&#91;Dimension&#93;:                       | Vektor                                                                                                                                                                                                                   | V3:1-10                        |
| uV&#91;Dimension&#93;:                      | Vektor mit lauter unterschiedlichen Werten                                                                                                                                                                               | uV3:I1-5                       |
| M&#91;Zeilen&#93;x&#91;Spalten&#93;:        | Matrix der Dimension &#91;Zeilen&#93;x&#91;Spalten&#93;                                                                                                                                                                  | M3x3:1-10                      |
| M&#91;Dimension&#93;:                       | Matrix der Dimension &#91;Dimension&#93;x&#91;Dimension&#93; mit einer Determinante ungleich Null                                                                                                                        | M3:1-10                        |
| P&#91;Grad&#93;:                            | Polynom der Ordnung &#91;Grad&#93; in der Variablen s **Noch nicht realisiert**                                                                                                                                          | P3:1-10                        |
| B&#91;Zählergrad&#93;,&#91;Nennergrad&#93;: | Polynombruch in der Variablen s mit definiertem Zählergrad und Nennergrad **Noch nicht realisiert**                                                                                                                      | B2,3:1-20                      |
| C&#91;ziffern&#93;:                         | komplexe Zahl mit einer definierten Anzahl gültiger Ziffer                                                                                                                                                               | C3:1-10                        |
| C:                                          | komplexe Zahl mit zufälligem Winkel zwischen 0° und 360°                                                                                                                                                                 | C:1-10                         |
|                                             | komplexe Zahl mit Betrag und Winkel in Grad                                                                                                                                                                              | C:1-10arg10-90                 |
|                                             | komplexe Zahl mit Realteil und Imaginärteil (j als imaginäre Einheit)                                                                                                                                                    | C:1-10j1-10                    |
|                                             | komplexe Zahl mit Realteil und Imaginärteil (i als imaginäre Einheit)                                                                                                                                                    | C:1-10i1-10                    |
| F&#91;ziffern&#93;:                         | Gleitkommazahl mit einer definierten Anzahl gültiger Ziffern                                                                                                                                                             | F3:5-9                         |
| &#91;ziffern&#93;:                          | Gleitkommazahl aus einem Bereich mit einer definierten Anzahl von äquidistanten Werten                                                                                                                                   | 5:2-9                          |
| S:                                          | Zeichenketten durch Beistrich getrennt. Ein Beistrich muss mit einem Backslash verblockt werden!                                                                                                                         | S:rot,grün,blau                |
| R:                                          | Regulärer Ausdruck: Erzeugt einen String auf den der reguläre Ausdruck trifft.                                                                                                                                           | R:&#91;a-m&#93;x?&#91;^B&#93;+ |
| R&#91;stellen&#93;:                         | Regulärer Ausdruck erzeugt einen String mit &#91;stellen&#93; Zeichen                                                                                                                                                    | R5:.+                          |
| R&#91;minstellen&#93;-&#91;maxstellen&#93;: | Regulärer Ausdruck mit einen Stellenanzahl von "minstellen" bist "maxstellen"                                                                                                                                            | R5-8:&#91;a-z&#93;+&#93;d+     |
| sI:wert,wert,wert                           | erzeugt Ganzzahl-Datensätze aus den angegebenen Werten, wobei die Reihenfolge der Werte wie angegeben beibehalten wird! (Zahlenbereiche sind hier nicht erlaubt!!)                                                       | sI:5,78,2,-5,4                 |
| sF:wert,wert,wert                           | erzeugt Gleitkomma-Datensätze aus den angegebenen Werten, wobei die Reihenfolge der Werte wie angegeben beibehalten wird! (Zahlenbereiche sind hier nicht erlaubt!!)                                                     | sF:34.5,3.4,6,5,-43.4          |
| sS:wert,wert,wert                           | erzeugt String-Datensätze aus den angegebenen Werten, wobei die Reihenfolge der Werte wie angegeben beibehalten wird! (Zahlenbereiche sind hier nicht erlaubt!!) Ein Beistrich muss mit einem Backslash verblockt werden! | sS:Hut,Kappe,Hose              |
| Startwert:Schrittweite:Endwert              | erzeugt Werte zwischen Startwert und Endwert mit einem Abstand von Schrittweite zwischen den Werten                                                                                                                      | 2:0.1:5                        |
                                      

#### Bereichsdefinitionen
Folgende Bereichsdefinitionen sind möglich:

| Beschreibung                                             | Beispiel     |                                         |
|----------------------------------------------------------|--------------|-----------------------------------------|
| Zahl                                                     | 45           |                                         |
| Zahl mit Einheitenvielfachen                             | 15k          |                                         |
| mehrere Zahlen, durch Beistrich getrennt                 | 34,15k,24.4m |                                         |
| Zahlenbereich mittels Bindestrich                        | 3-15         |                                         |
| Ganzzahl-Bereiche                                        | I3-15        |                                         |
| Eine bestimmte Anzahl von Werten aus einem Zahlenbereich | 13:45-130    |                                         |
| Werte einer arithmetischen Folge                         | 2:3:15       | 2,5,8,11,14                             |
| Werte einer geometrischen Folge                          | 3*2:100      | 3,6,12,24,48,96                         |
| Normreihe                                                | E12:10k-80k  | 10k,12k,15k,22k,27k,33k,39k,47k,56k,68k |
| Dezimale Reihe                                           | D2:10-600    | 10,50,100,500                           |


Mögliche Normreihen mit logarithmisch verteilten Werten pro Dekade: E3,E6,E12,E24,E48

Mögliche dezimale Reihen mit gleicheverteilten Werten pro Dekade: D2, D5, D10, D20, D40

Mögliche Einheitenvielfache: m,u,n,p,f,a,k,M,G,T

### Einheiten

* Als [Einheit](../Einheit/index.md) kann jede gültige SI Einheit angegeben werden
* Beginnt die Einheit mit einem Gleichheitszeichen, so wird die Einheit bei der Darstellung der Variable in der angegebenen Form und mit dem angegebenen Prefix erzwungen.
* Als Sondereinheiten sind zulässig

| dB  | Dezibel           |
|-----|-------------------|
| %   | Prozent           |
| ppm | parts per million |
| °   | Grad              |
| €   | Euro              |
| $   | Dollar            |


* Bei komplexen Zahlen kann durch Beistrich getrennt die Darstellung der komplexen Zahl definiert werden. Folgende Darstellungsvarianten sind zulässig:
