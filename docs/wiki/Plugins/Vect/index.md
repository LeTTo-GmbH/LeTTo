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

> **Ausbaustufen:** Diese Seite beschreibt Koordinatensystem, Zeichenelemente, Vektoren und Vektorfelder.
> Die Eingabe von Vektoren durch Schüler mit Bewertung folgt.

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
| `fvec(E,x,y)` | Feldvektor des Feldes E im Punkt x/y, im Maßstab des Feldes; mit `tip` an der Pfeilspitze | `fvec(E,0cm,2cm,tex="ec E")` |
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
| `color=`, `tex=`, `text=` | Farbe und Name des Feldes in der Legende | `color=blue,tex="ec B"` |
| `marker=off` | keine Symbole für Ladungen, Ströme, Quellen und Wirbel | `marker=off` |

## Bedienung
* **Mausrad**: zoomen, **Ziehen**: verschieben, **Touch**: mit zwei Fingern zoomen und verschieben.
* **Strg+Mausrad** oder die Pfeil-Knöpfe rechts unten: Vektoren länger bzw. kürzer zeichnen, unabhängig vom
  Koordinatensystem. Das Haus führt zur Startansicht zurück (auch für den Maßstab der Vektoren).

## Beispiele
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
