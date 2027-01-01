# Chemie – Formeln, Elemente, Moleküle und Kristalle
Chemie zeigt Formeln, Reaktionsgleichungen, Periodensystem, Atommodelle, Moleküle, Kristallgitter und Gefahrensymbole. Zu den meisten gibt es auch eine Eingabe für Schüler mit automatischer Bewertung.

**Deutsch** · [English](en/index.md) · [Français](fr/index.md) · [Español](es/index.md)

![Strukturformel, räumliches Molekül, Kristallgitter und Orbital](molekuele.png)

*Strukturformel, räumliches Molekül, Kristallgitter und Orbital*

![Schüler zeichnen ein Molekül, auch mit dem Finger am Handy](zeichnen.png)

*Schüler zeichnen ein Molekül, auch mit dem Finger am Handy*

![Konfigurationsdialog mit Vorlagen und den passenden Einstellungen](dialog.png)

*Konfigurationsdialog mit Vorlagen und den passenden Einstellungen*

{% raw %}
Jede Zeile enthält eine Einstellung <code>name = wert</code>; mehrere in einer Zeile trennt ein Strichpunkt. Kommentare beginnen mit <code>//</code>. Variablen der Frage stehen als <code>{name}</code>; <code>wahl({n}, HCl, H2SO4, HNO3)</code> wählt mit einer Zahl aus einem Datensatz einen Text aus.

```text
molekuel = Ethanol
eingabe = zeichnen
```

<code>[PIG Chemie1 ""]</code> zeigt das Bild der Konfiguration. Ein Plugin genügt für viele Bilder: <code>[PIG Chemie1 "H2SO4"]</code> oder <code>[PIG Chemie1 "molekuel=Ethanol;3d;w50"]</code> zeigt das Angegebene. <code>w50</code> ist die Breite in Prozent. Bei einer Eingabe zeigt <code>[PIG Chemie1 "loesung"]</code> die Lösung; das gehört nur in den Lösungsweg oder das Feedback.

## Formeln und Gleichungen

| Einstellung | Bedeutung |
|---|---|
| <code>formel = H2SO4</code> | Formel, auch als Lösung bei <code>eingabe = formel</code>; mehrere erlaubte Schreibweisen mit <code>&#124;</code> trennen |
| <code>gleichung = 2 H2 + O2 -&gt; 2 H2O</code> | Reaktionsgleichung |
| <code>ausgleichen = ja</code> | berechnet die kleinsten ganzzahligen Koeffizienten |
| <code>zeige = masse</code> | Formel mit molarer Masse; <code>stellen = 2</code> legt die Nachkommastellen fest |
| <code>stellen = 2</code> | Nachkommastellen der molaren Masse |
| <code>text = Schwefelsäure:</code> | Text vor der Formel oder über dem Bild |
| <code>groesse = 24</code> | Schriftgröße der Formel |

## Schreibweise von Formeln

| Schreibweise | Bedeutung |
|---|---|
| <code>SO4^2-  Na+  [Cu(NH3)4]^2+</code> | Ladung am Ende; auch <code>SO42-</code> und <code>Fe3+</code> werden verstanden, bei mehrstelligen Indizes immer <code>^</code> schreiben |
| <code>CuSO4*5H2O</code> | Kristallwasser |
| <code>^14C  ^{14}_{6}C</code> | Massenzahl und Ordnungszahl |
| <code>CH3-CH2-OH  CH2=CH2  CH#CH</code> | Einfach-, Doppel- und Dreifachbindung |
| <code>NaCl(aq)</code> | Zustand: <code>(s)</code> fest, <code>(l)</code> flüssig, <code>(g)</code> gasförmig, <code>(aq)</code> in Wasser gelöst |
| <code>-&gt;  &lt;=&gt;  &lt;-&gt;</code> | Reaktion, Gleichgewicht, Mesomerie; Text am Pfeil: <code>-&gt;[oben][unten]</code> |

## Elemente und Atome

| Einstellung | Bedeutung |
|---|---|
| <code>periodensystem = ja</code> | Periodensystem; <code>hauptgruppen</code> zeigt nur die acht Hauptgruppen |
| <code>perioden = 1-4</code> | nur diese Perioden |
| <code>faerben = kategorie</code> | Farben nach <code>kategorie</code>, <code>block</code>, <code>en</code> (Elektronegativität), <code>zustand</code> (bei 20 °C) oder <code>nein</code> |
| <code>markiere = Na, gruppe 17</code> | Elemente rot umranden; auch <code>periode 2</code>, <code>block d</code>, <code>edelgase</code> |
| <code>verdecke = Na, Cl</code> | Felder mit Fragezeichen statt Symbol |
| <code>namen = ja</code> | Elementnamen; bei <code>ghs</code> die Nummern, bei <code>schwingung</code> Name und Wellenzahl |
| <code>masse = nein</code> | Atommassen im Periodensystem ein- oder ausblenden |
| <code>legende = nein</code> | keine Legende |
| <code>atom = ^23Na</code> | Schalenmodell; Ionen mit <code>Na+</code>, Neutronen nur mit Massenzahl |
| <code>konfiguration = Fe</code> | Elektronenkonfiguration; <code>darstellung = kaesten</code>, <code>text</code> oder <code>edelgas</code> |
| <code>orbital = 2pz</code> | Orbital: <code>1s</code>, <code>2px</code>, <code>2py</code>, <code>2pz</code>, <code>3dxy</code>, <code>3dxz</code>, <code>3dyz</code>, <code>3dx2-y2</code>, <code>3dz2</code>. Gezeigt ist die Winkelabhängigkeit, die Farben sind die Vorzeichen. |

## Moleküle

| Einstellung | Bedeutung |
|---|---|
| <code>molekuel = Ethanol</code> | deutscher Name oder Formel eines bekannten Stoffes oder ein SMILES-Text wie <code>CC(=O)O</code>, den zum Beispiel PubChem oder Wikipedia angibt |
| <code>darstellung = skelett</code> | <code>skelett</code>, <code>valenz</code> (alle Atome), <code>lewis</code> (mit Elektronenpaaren) oder <code>3d</code> zum Drehen |
| <code>stil = kugelstab</code> | räumliche Bilder: <code>kugelstab</code>, <code>kalotten</code> oder <code>staebe</code> |
| <code>drehen = ja</code> | räumliche Bilder drehen sich von selbst |
| <code>nummern = ja</code> | Atomnummern für <code>loesung = atome 2, 3</code> |
| <code>schwingung = H2O</code> | Molekülschwingung von <code>H2O</code>, <code>CO2</code>, <code>SO2</code>, <code>NH3</code>, <code>HCl</code> oder <code>N2</code> |
| <code>mode = 1</code> | Nummer der Schwingung |

## Kristalle und Gefahrensymbole

| Einstellung | Bedeutung |
|---|---|
| <code>gitter = NaCl</code> | Typ <code>sc</code>, <code>krz</code>, <code>kfz</code>, <code>hdp</code>, <code>diamant</code>, <code>graphit</code>, <code>zinkblende</code>, <code>fluorit</code> oder Stoff wie <code>NaCl</code>, <code>CsCl</code>, <code>ZnS</code>, <code>CaF2</code>, <code>MgO</code>, <code>Fe</code>, <code>Cu</code>, <code>Mg</code>, <code>Si</code> |
| <code>zellen = 2</code> | 1 bis 3 Elementarzellen je Richtung |
| <code>ghs = 2, 6</code> | Gefahrensymbole: 1 explosiv, 2 entzündbar, 3 brandfördernd, 4 Gas unter Druck, 5 ätzend, 6 giftig, 7 reizend, 8 gesundheitsgefährdend, 9 umweltgefährlich. Vereinfachte Zeichnungen, nicht zum Kennzeichnen von Behältern. |

## Eingabe durch Schüler

| Einstellung | Bedeutung |
|---|---|
| <code>eingabe = formel</code> | Formel eintippen |
| <code>eingabe = koeffizienten</code> | Gleichung ausgleichen; die Lösung wird berechnet, wenn keine Koeffizienten angegeben sind |
| <code>eingabe = gleichung</code> | ganze Gleichung eintippen |
| <code>eingabe = element</code> | Elemente im Periodensystem antippen, Lösung z. B. <code>loesung = gruppe 17</code> |
| <code>eingabe = felder</code> | verdeckte Elementsymbole eintragen, die Felder stehen in <code>verdecke</code> |
| <code>eingabe = atom</code> | Protonen, Neutronen und Elektronen je Schale zu <code>atom</code> angeben |
| <code>eingabe = konfiguration</code> | Elektronen in Kästchen eintragen, mit <code>darstellung = text</code> eintippen |
| <code>eingabe = zeichnen</code> | Molekül zeichnen; <code>bewertung = struktur</code> (Standard), <code>raum</code> mit Keilbindungen oder <code>summe</code> |
| <code>eingabe = isomer</code> | Isomere zu einer Summenformel in <code>formel</code> zeichnen; <code>anzahl = 2</code> verschiedene, ein Molekül in <code>molekuel</code> zählt nicht |
| <code>eingabe = markieren</code> | Atome oder Bindungen antippen. <code>loesung</code>: <code>chiral</code>, <code>hydroxy</code>, <code>carbonyl</code>, <code>carboxy</code>, <code>aldehyd</code>, <code>keto</code>, <code>ester</code>, <code>ether</code>, <code>amino</code>, <code>amid</code>, <code>nitro</code>, <code>halogen</code>, <code>aromat</code>, <code>doppelbindung</code>, <code>polar</code>, ein Element oder <code>atome 2, 3</code> |
| <code>eingabe = oxidationszahlen</code> | Oxidationszahlen zu <code>formel</code> oder <code>molekuel</code> |
| <code>eingabe = elektronenpaare</code> | freie Elektronenpaare und Ladungen zu <code>molekuel</code> ergänzen |
| <code>eingabe = ghs</code> | passende Gefahrensymbole antippen |
| <code>loesung = gruppe 17</code> | Lösung bei <code>eingabe = element</code> und <code>markieren</code> |
| <code>vorgabe = edukte</code> | bei <code>eingabe = gleichung</code>: <code>edukte</code> oder <code>produkte</code> stehen in der Aufgabe |
| <code>oxidation = +1, +7, -2</code> | Oxidationszahlen selbst angeben, wenn sie aus der Formel nicht eindeutig sind |
| <code>anzahl = 2</code> | Anzahl der Isomere |
| <code>elemente = C, H, O</code> | nur diese Elemente im Zeichenfeld anbieten |

## Bewertung

| Einstellung | Bedeutung |
|---|---|
| <code>bewertung = summe</code> | Formeln: Atome und Ladung zählen (Standard); <code>schreibweise</code>: auch Reihenfolge und Klammern |
| <code>vielfache = 50%</code> | Punkte, wenn eine Gleichung ausgeglichen ist, aber nicht mit den kleinsten Zahlen: <code>ja</code> (Standard), <code>nein</code> oder ein Anteil |
| <code>zustand = ja</code> | der Zustand muss angegeben werden |
| <code>teilpunkte = nein</code> | nur eine völlig richtige Antwort zählt; beim Zeichnen legt <code>teilpunkte = 40%</code> den Anteil für die richtige Summenformel fest (Standard 25 %) |
| <code>tautomere = ja</code> | beim Zeichnen gelten auch tautomere Formen |

## Rechnen

| Aufruf | Ergebnis |
|---|---|
| <code>plugin("Chemie1","M","H2SO4")</code> | molare Masse, ohne Formel die der Konfiguration. Mit Einheit: <code>n*1'mol'*plugin("Chemie1","M")</code> |
| <code>plugin("Chemie1","koeffizient","O2")</code> | Koeffizient in der Gleichung der Konfiguration |
| <code>plugin("Chemie1","anteil","H2SO4","O")</code> | Massenanteil; <code>anzahl</code> ergibt die Zahl der Atome |
| <code>plugin("Chemie1","Z","Fe")</code> | Ordnungszahl; ebenso <code>en</code>, <code>gruppe</code>, <code>periode</code>, <code>valenz</code>, <code>ladung</code> |
| <code>plugin("Chemie1","oxidation","KMnO4","Mn")</code> | Oxidationszahl |
| <code>plugin("Chemie1","gitter","NaCl","kz")</code> | Kristallgitter: <code>kz</code> Koordinationszahl, <code>atome</code> je Zelle, <code>packung</code>, <code>dichte</code>, <code>kante</code>, <code>abstand</code> |

Teilpunkte: Formel mit falscher Ladung oder Schreibweise die Hälfte. Gleichung: die Hälfte für die richtigen Stoffe, die Hälfte für die Koeffizienten. Bei Auswahlen hebt jede falsche eine richtige auf.

Die Atommassen sind gekürzte IUPAC-Werte, bei Elementen ohne stabiles Isotop die Massenzahl des langlebigsten. Räumliche Formen sind berechnet und können von Messwerten etwas abweichen.

{% endraw %}

## Hinweise
Molekülformen und der Vergleich gezeichneter Moleküle werden am Server mit der freien Bibliothek [OpenChemLib](https://github.com/Actelion/openchemlib) (BSD-Lizenz) berechnet. Der Browser lädt nichts von fremden Servern, und die Lösung einer Eingabe bleibt am Server. Alle Bilder werden auch gedruckt, bei Eingaben mit der Antwort oder mit Platz dafür. Proteine, Polymere und die Erkennung systematischer Namen sind nicht enthalten.

[Plugins](../index.md)
