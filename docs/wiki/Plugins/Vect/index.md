# Vect
Vect zeichnet **Vektoren** und **Vektorfelder** (Feldlinien, Pfeilraster, Äquipotentiallinien) in ein kartesisches
Koordinatensystem, das im Browser gezoomt und verschoben werden kann.
Die Achsen dürfen eine beliebige Einheit haben (ohne Einheit, m, cm, V, A ...). Vektoren mit einer anderen Einheit als
die Achsen (Kräfte, Geschwindigkeiten, Feldstärken ...) werden in einem eigenen **Maßstab je Einheit** gezeichnet,
den die Legende anzeigt und den der Schüler unabhängig vom Koordinatensystem verändern kann.

<img src="beispiel-kraefte.png" width="300" alt="Kräfte an einem Balken"> <img src="beispiel-feld.png" width="300" alt="Feldvektoren mit Maßstab">

Vect baut auf [EasyPlot](../EasyPlot/index.md) auf und wird genauso konfiguriert: Achsen, Zeichenelemente
(Linien, Rechtecke, Polygone, Kreise, Ellipsen, Texte ...), Funktionen, Animation mit Schiebereglern und `zoom=`
gelten unverändert. Das Koordinatensystem ist immer kartesisch (`xy`) und standardmäßig im Maßstab 1:1.


## Vektoren

| Befehl | Beschreibung | Beispiel |
|---|---|---|
| `vec(x0,y0,vx,vy)` | Vektor mit den Komponenten vx/vy, der im Punkt x0/y0 angreift. Auch als `vec([x0,y0],[vx,vy])`, z. B. mit Vektoren aus der Berechnung. | `vec(1m,2m,3N,4N,tex="\vec F_1")` |
| `vecp(x0,y0,betrag,winkel)` | Vektor mit Betrag und Winkel. Ein Winkel ohne Einheit ist in **Grad**, mathematisch positiv ab der x-Achse; mit Einheit (`rad`, `°`) gilt diese. | `vecp(0,0,5N,30,color=red)` |
| `tip` | Der Angriffspunkt ist die **Pfeilspitze** statt der Pfeilbasis (z. B. Druckkräfte, Kräfte auf eine Fläche). | `vec(2,2,3N,0,tip)` |
| `arrow(x1,y1,x2,y2)` | Vektor vom Start- zum Endpunkt im Koordinatensystem. | `arrow(0,0,3,4)` |
| `vect([[x,y],...])` | Ortsvektoren vom Ursprung zu den Punkten. | `vect([[2,2],[3,-1]])` |

Alle Angaben der Zeichenelemente gelten auch für Vektoren: `color=`, `size=`, `style=`, `text=`, `tex=`,
`textposition=`, `textsize=` usw.

Punkte und Vektoren können überall (Zeichenelemente, Feldbausteine, `ivec`/`ivecp`) statt mit zwei Werten auch als
Vektor `[x,y]` oder als Vektorvariable aus der Berechnung angegeben werden: `vec(P,F)`, `charge(E,P,Q)`,
`ivec(F,P,Fx,Fy)` oder `ivec(F,P,F)` mit `P:[1m,0m]` und `F:[0N,2kN]`
(siehe [EasyPlot](../EasyPlot/index.md#punkte-und-vektoren-als-vektor-angeben)).

### Maßstab
* Hat ein Vektor **dieselbe Einheit wie die Achsen** (z. B. ein Ortsvektor in m bei Achsen in m), wird er direkt im
  Koordinatensystem gezeichnet.
* Hat er eine **andere Einheit**, wird er im Maßstab seiner Einheit gezeichnet. Alle Vektoren einer Einheit (genauer:
  einer physikalischen Größe, also N und kN gemeinsam) haben denselben Maßstab. Die Legende zeigt ihn als
  „Maßstab: 1 Kästchen ≙ Wert“; beim Zoomen passt sich der Wert an die Teilung an.
* Ohne Angabe wird der Maßstab so gewählt, dass der größte Vektor etwa ein Viertel des Bildausschnitts lang ist
  (gerundet auf 1, 2, 5 ...). Mit `vscale=` wird er fest vorgegeben:

| Parameter | Beschreibung | Beispiel |
|---|---|---|
| `vscale=wert` | Eine Längeneinheit der Achsen entspricht `wert` (bei Achsen in m: 1 m ≙ 10 N). | `vscale=10N` |
| `vscale=name:wert` | Wie oben, die Legende schreibt den Namen dazu („Maßstab F: ...“). | `vscale=F:10N` |

Zusammengesetzte Einheiten stehen wie überall in LeTTo in Hochkommas: `500'V/m'`, `3'm/s'`, `4.5'm/s^2'`.
Ohne Hochkommas wird z. B. `500V/m` nicht als Wert mit Einheit erkannt, der Maßstab gilt dann als fehlerhaft.

## Zeigerdiagramme

Mit `komplex` wird die komplexe Ebene gezeichnet: waagrecht der Realteil (Re), senkrecht der Imaginärteil (Im).
Zeiger in der Einheit der Achsen (z. B. V) haben ihre Skala links und unten, Zeiger mit einer anderen Einheit
(z. B. A) rechts und oben. Beide Skalen haben denselben Nullpunkt und sind für Re und Im gleich geteilt.
Fußpunkte werden in der Einheit der Achsen angegeben, `vscale=` legt den Startmaßstab der zweiten Größe fest.

| Bedienung | Wirkung |
|---|---|
| Mausrad | beide Größen zoomen |
| Umschalt+Mausrad oder `U+` / `U−` | nur die Größe der Achsen (Spannung) |
| Strg+Mausrad oder `I+` / `I−` | nur die zweite Größe (Strom) |

```
komplex;x:-2V,12V;y:-6V,8V;vscale=I:0.1A;
vec(0V,0V,8V,0V,color=blue,tex="\underline U_R");vec(8V,0V,0V,6V,color=blue,tex="\underline U_L");
vec(0V,0V,0.5A,0A,color=red,tex="\underline I")
```

## Vektorfelder
Ein Vektorfeld wird aus **Bausteinen** zusammengesetzt. Der erste Parameter jedes Bausteins ist der **Name des Feldes**:
Bausteine mit gleichem Namen werden überlagert (z. B. zwei Ladungen), verschiedene Namen ergeben eigene Felder mit eigener
Farbe und eigenem Eintrag in der Legende. Feldlinien, Pfeilraster und Äquipotentiallinien berechnet der Browser für den
sichtbaren Ausschnitt neu, auch beim Zoomen, Verschieben und bei der Animation.

<img src="beispiel-ladungen.png" width="300" alt="Feld zweier Ladungen"> <img src="beispiel-leiter.png" width="300" alt="Magnetfeld zweier Leiter">

<img src="beispiel-stroemung.png" width="300" alt="Parallelströmung mit Quelle und Senke"> <img src="beispiel-formel.png" width="300" alt="Formelfelder">

| Baustein | Beschreibung | Beispiel |
|---|---|---|
| `charge(E,x0,y0,q)` | Punktladung q, E = q/(4πε₀r²), Symbol ⊕/⊖ | `charge(E,-2cm,0cm,1nC)` |
| `dipole(E,x0,y0,px,py)` | Dipol mit dem Dipolmoment [px,py] | `dipole(E,0,0,0'C*m',1e-11'C*m')` |
| `current(B,x0,y0,I)` | Linienstrom senkrecht zur Ebene, B = μ₀I/(2πr). I > 0 fließt aus der Ebene heraus (⊙), I < 0 hinein (⊗). | `current(B,0cm,0cm,10A)` |
| `source(v,x0,y0,Q)` | Quelle (Q > 0) oder Senke (Q < 0) einer ebenen Strömung, v = Q/(2πr) | `source(v,-1,0,5)` |
| `vortex(v,x0,y0,Γ)` | Potentialwirbel, v = Γ/(2πr), linksdrehend für Γ > 0 | `vortex(v,0,0,3)` |
| `uniform(E,Ex,Ey)` | homogenes Feld | `uniform(E,200'V/m',0'V/m')` |
| `field(E,[Fx,Fy])` | Formel in den Achsenvariablen x und y, auch `field(E,Fx,Fy)` | `field(F,[-y,x])` |
| `potential(E,φ)` | Feld aus einem Potential, E = −grad φ | `potential(V,x^2-y^2)` |
| `fvec(E,x,y)` | Feldvektor des Feldes E im Punkt x/y, im Maßstab des Feldes; mit `tip` an der Pfeilspitze | `fvec(E,0cm,2cm,tex="\vec E")` |
| `odot(x,y)`, `otimes(x,y)` | Symbol ⊙ (aus der Ebene heraus) bzw. ⊗ (in die Ebene hinein) | `odot(1cm,1cm)` |

Ist die Stärke (q, I, p ...) **ohne Einheit** angegeben, rechnet Vect mit ε₀ = μ₀ = 1 (z. B. für Felder ohne
physikalische Einheiten). Mit Einheit gelten die Naturkonstanten, und das Feld bekommt seine Einheit (V/m, T ...) und
damit einen eigenen Maßstab wie die Vektoren. Werte aus der Berechnung und Animationsparameter sind überall erlaubt.

### Darstellung
Die Angaben stehen bei einem beliebigen Baustein des Feldes:

| Parameter | Beschreibung | Beispiel |
|---|---|---|
| `lines=n` | Anzahl der Feldlinien (Standard 10, 0 = keine). Bei Ladungen und Quellen gilt n für die größte Ladung, kleinere bekommen anteilig weniger Linien; die Linien beginnen an den positiven Ladungen. Felder ohne Ladungen (homogen, Ströme, Wirbel, Formeln) bekommen gleichmäßig verteilte Linien. | `lines=16` |
| `start=[[x,y],...]` | Feldlinien durch diese Punkte statt automatisch verteilter Linien | `start=[[0,1],[0,2]]` |
| `equi=n` | etwa n Äquipotentiallinien (gestrichelt) in runden Abständen. Nur bei wirbelfreien Feldern: bei Strömen, Wirbeln und Formelfeldern mit Wirbeln erscheint im Konfigurationsdialog ein Hinweis. | `equi=10` |
| `equicolor=farbe` | eigene Farbe der Äquipotentiallinien | `equicolor=gray` |
| `grid=n` | Pfeilraster mit n Pfeilen in waagrechter Richtung, Länge nach dem Betrag im Maßstab des Feldes (siehe Maßstab oben) | `grid=10` |
| `fixed` | Pfeilraster mit gleich langen Pfeilen, der Betrag zeigt sich in der Farbstärke | `grid=10,fixed` |
| `color=`, `tex=`, `text=` | Farbe und Name des Feldes in der Legende | `color=blue,tex="\vec B"` |
| `flow=n` | n Teilchen wandern im Browser mit dem Feld, schneller wo das Feld stärker ist (Knopf links oben: anhalten/weiter; nicht im Druckbild) | `flow=50` |
| `marker=off` | keine Symbole für Ladungen, Ströme, Quellen und Wirbel | `marker=off` |

## Eingabe von Vektoren
Mit `ivec` bzw. `ivecp` legt der Lehrer fest, welche Vektoren der Schüler einzeichnen muss. Die Eingabeart
`input=vect` wird dabei automatisch gesetzt.

<img src="beispiel-eingabe.png" width="380" alt="Eingabe von Kräften mit Kästchen links neben dem Bild">

* Links neben dem Bild steht für jeden Vektor ein **Kästchen** mit Name, Farbe, Wert und Einheit (bei wenig Platz
  über dem Bild). Ein Klick wählt den Vektor.
* Der Schüler **zieht** den Vektor im Bild vom Fuß zur Spitze. Fuß, Spitze und der ganze Pfeil lassen sich danach
  verschieben; Rechtsklick (Touch: lange drücken) löscht, Strg+Z macht rückgängig.
* Unter den Kästchen stehen die **Felder** des gewählten Vektors, je Zeile zwei: Ort x | y, Betrag | Winkel (Grad,
  mathematisch positiv ab der x-Achse) und Komponente x | y. Alle Felder lassen sich eingeben; wird Betrag oder Winkel
  geändert, rechnen sich die Komponenten nach und umgekehrt. Eingetippte Werte gelten sofort; der Betrag muss nicht
  maßstäblich ins Bild passen.
* **Einrasten** (abschaltbar) rundet beim Ziehen den Winkel auf 1°, den Betrag auf ein Zehntel Kästchen und den
  Ort auf ein Fünftel der Achsenteilung.

Die **Lösung** steht nur in der Plugin-Konfiguration (Zahlen mit Einheit oder Variablen aus dem Datensatz bzw. der
Berechnung) und wird nicht an den Browser geschickt. Das Lösungsfeld der Teilfrage wird für Vect nicht verwendet.

| Befehl/Parameter | Bedeutung | Beispiel |
|---|---|---|
| `ivec(F,x0,y0,vx,vy)` | Vektor F mit Angriffspunkt x0/y0 und den Komponenten vx/vy (auch `ivec(F,[x0,y0],[vx,vy])`) | `ivec(FA,0.5m,0m,0N,FA)` |
| `ivec(F,vx,vy)` | ohne Angriffspunkt: der Ort zählt nicht | `ivec(v,3'm/s',4'm/s')` |
| `ivecp(F,x0,y0,betrag,winkel)` | Lösung mit Betrag und Winkel (ohne Einheit in Grad, mit Einheit wie angegeben) | `ivecp(G,2m,1m,G,-90,tip)` |
| `pos=` | Prüfung des Ortes: `exact` Angriffspunkt (Standard), `line` auf der Wirkungslinie, `any` egal, `fixed` vorgegeben (der Schüler zeichnet nur Betrag und Richtung) | `pos=line` |
| `tip` | der Angriffspunkt liegt an der Pfeilspitze | `tip` |
| `color=`, `tex=`, `text=`, `unit=` | Farbe, Name und Einheit im Kästchen (Standard: Einheit der Lösung) | `tex="\vec F_A",unit=kN` |
| `w=` | Gewicht des Vektors in der Gesamtwertung (Standard 1) | `w=2` |
| `wpos=`, `wang=`, `wbet=` | Gewichte von Ort, Richtung und Betrag (je Standard 1) | `wpos=0.5` |
| `tolpos=` | Toleranz des Ortes: mit Einheit oder in % der kleineren Bildseite | `tolpos=5cm` |
| `tolang=` | Toleranz der Richtung in Grad | `tolang=5` |
| `tolbet=` | Toleranz des Betrags: mit Einheit oder in % | `tolbet=2%` |
| `group=` | Vektoren derselben Gruppe dürfen in beliebiger Reihenfolge eingezeichnet werden | `group=a` |
| `alt=[...]` | weitere gleichwertige Lösung, auch mehrmals; es zählt die beste | `alt=[0m,0m,-1N,0N]` |
| `score=streng` | nur volle oder keine Punkte | `score=streng` |

### Bewertung
Jeder Vektor bekommt Teilpunkte für **Ort**, **Richtung** und **Betrag** nach ihren Gewichten; bei `pos=any` und
`pos=fixed` zählen nur Richtung und Betrag. Die gewichtete Summe aller Vektoren ist der Anteil an den Punkten des
Fragefelds. Nicht eingezeichnete Vektoren zählen 0.

Ohne eigene Angaben gelten die Toleranzen der Frage: bei relativer Toleranz t der Betrag auf t genau, die
Richtung auf t·180° (mindestens 1°) und der Ort auf t mal die kleinere Bildseite; bei absoluter Toleranz der Betrag
absolut, die Richtung auf 2° und der Ort auf 1 % der Bildseite.

Ohne `vscale=` wird der Maßstab der Vektoren aus der Größenordnung der Lösung gewählt. Soll die Legende keinen
Hinweis auf die Lösung geben, wird der Maßstab mit `vscale=` vorgegeben.

## Animation
Wie in EasyPlot erzeugt `anim=name:von,bis,...` höchstens 5 Schieberegler unter dem Bild (siehe
[EasyPlot](../EasyPlot/index.md)). Feldbausteine, Vektoren und Zeichenelemente dürfen von den Reglern abhängen; Feldlinien,
Äquipotentiallinien und Pfeilraster werden bei jeder Änderung neu berechnet. Das Druckbild zeigt den Bildwert (`bild=`).

Unabhängig davon lässt `flow=n` bei einem Feld n Teilchen mit dem Feld wandern, z. B. für Strömungen:
```
x:-4,4;y:-3,3;uniform(v,1,0,lines=10,color=blue,flow=60);source(v,-1,0,Q);source(v,1,0,-Q);anim=Q:0,10,start=4,text=Q
```

Einzugebende Vektoren (`ivec`) sollen nicht von einem Regler abhängen: die Lösung wird mit dem Bildwert bewertet,
der Konfigurationseditor zeigt dazu eine Warnung.

## Druckbild
Das Bild für Druck und PDF zeichnet der Server mit demselben Skript wie der Browser (GraalJS): Koordinatensystem,
Zeichenelemente, Vektoren, Feldlinien, Pfeilraster und Äquipotentiallinien mit den Bildwerten der Regler.

Beim Druck einer Prüfung mit Antworten (PDF) enthält das Bild auch die Eingabe des Schülers: die eingezeichneten
Vektoren mit ihren Namen und links oben eine Liste mit Betrag und Winkel jedes Vektors („nicht eingezeichnet“, wenn
einer fehlt). Die Kästchen und Schaltflächen der Eingabe fehlen dort, ebenso die wandernden Teilchen. TeX-Namen werden
im Druck vereinfacht geschrieben (`\vec F_A` als „FA“). Dieselbe Ansicht erscheint überall, wo das Plugin nur zur
Ansicht und nicht zur Eingabe angezeigt wird.

## Bedienung
* **Mausrad**: zoomen, **Ziehen**: verschieben, **Touch**: mit zwei Fingern zoomen und verschieben.
* **Strg+Mausrad** oder die Pfeil-Knöpfe rechts unten: Vektoren länger bzw. kürzer zeichnen, unabhängig vom
  Koordinatensystem. Das Haus führt zur Startansicht zurück (auch für den Maßstab der Vektoren).

## Beispiele
Auflagerkräfte eines Balkens einzeichnen (G, FA und FB aus der Berechnung):
```
x:-1m,6m;y:-2m,4m;rect(0.5m,0m,4.5m,0.5m,fillcolor=#f0d8a0);vec(2.5m,0.5m,0N,-G,tex="\vec G",tip,color=black);
ivec(FA,1m,0m,0N,FA,tip,tex="\vec F_A");ivec(FB,4m,0m,0N,FB,tip,tex="\vec F_B",color=blue)
```

Feldvektor in einem vorgegebenen Punkt einzeichnen (nur Betrag und Richtung werden bewertet):
```
x:-6cm,6cm;y:-4cm,4cm;charge(E,-2cm,0cm,Q,lines=12);charge(E,2cm,0cm,-Q);ivecp(E1,0cm,2cm,E1,0,pos=fixed,text=E)
```

Kräfte an einem Balken (G, FA, FB und F aus der Berechnung, z. B. G=2kN):
```
x:-1m,6m;y:-2m,4m;rect(0.5m,0m,4.5m,0.5m,fillcolor=lightgray);
vec(1m,0.5m,0N,-G,tex="\vec G",tip,color=black);vec(0.5m,0m,0N,FA,tex="\vec F_A");
vec(4.5m,0m,0N,FB,tex="\vec F_B");vecp(3m,0.5m,F,120,tex="\vec F",color=red,tip)
```

Geschwindigkeit und Beschleunigung bei der Kreisbewegung, mit Schieberegler für den Winkel:
```
x:-3m,3m;y:-3m,3m;circle(0m,0m,2m,color=gray);anim=phi:0,360,dauer=8s,text=φ;
vecp(2m*cos(phi),2m*sin(phi),v,phi+90,tex="\vec v",color=blue);
vecp(2m*cos(phi),2m*sin(phi),a,phi+180,tex="\vec a",color=red)
```

Feld zweier Ladungen mit Äquipotentiallinien und dem Feldvektor in einem Punkt (Q aus der Berechnung, z. B. Q=1nC):
```
x:-6cm,6cm;y:-4cm,4cm;charge(E,-2cm,0cm,Q,lines=12,equi=12,tex="\vec E");charge(E,2cm,0cm,-Q);
fvec(E,0cm,2cm,tex="\vec E")
```

Magnetfeld zweier Leiter mit entgegengesetzten Strömen (I=10A):
```
x:-5cm,5cm;y:-4cm,4cm;current(B,-1.5cm,0cm,I,lines=14,color=blue,tex="\vec B");current(B,1.5cm,0cm,-I);
fvec(B,0cm,2cm,tex="\vec B")
```

Parallelströmung mit Quelle und Senke, die Stärke Q mit einem Schieberegler:
```
x:-4,4;y:-3,3;uniform(v,1,0,lines=14,color=blue);source(v,-1,0,Q);source(v,1,0,-Q);anim=Q:0,10,start=4,text=Q
```

Homogenes Feld mit Pfeilraster und Äquipotentiallinien:
```
x:-4cm,4cm;y:-3cm,3cm;uniform(E,200'V/m',100'V/m',grid=8,lines=6,equi=8)
```

Feldvektoren mit vorgegebenem Maßstab (Achsen in cm, Feldstärke in V/m):
```
x:-4cm,4cm;y:-3cm,3cm;vscale=E:500'V/m';point(0cm,0cm,"Q",color=red);
vecp(2cm,0cm,E1,0,tex="\vec E_1",color=red);vecp(0cm,2cm,E1,90,color=red)
```
