# Vect
Vect zeichnet **Vektoren** in ein kartesisches Koordinatensystem, das im Browser gezoomt und verschoben werden kann.
Die Achsen dürfen eine beliebige Einheit haben (ohne Einheit, m, cm, V, A ...). Vektoren mit einer anderen Einheit als
die Achsen (Kräfte, Geschwindigkeiten, Feldstärken ...) werden in einem eigenen **Maßstab je Einheit** gezeichnet,
den die Legende anzeigt und den der Schüler unabhängig vom Koordinatensystem verändern kann.

<img src="beispiel-kraefte.png" width="300" alt="Kräfte an einem Balken"> <img src="beispiel-feld.png" width="300" alt="Feldvektoren mit Maßstab">

Vect baut auf [EasyPlot](../EasyPlot/index.md) auf und wird genauso konfiguriert: Achsen, Zeichenelemente
(Linien, Rechtecke, Polygone, Kreise, Ellipsen, Texte ...), Funktionen, Animation mit Schiebereglern und `zoom=`
gelten unverändert. Das Koordinatensystem ist immer kartesisch (`xy`) und standardmäßig im Maßstab 1:1.

> **Ausbaustufen:** Diese Seite beschreibt die erste Ausbaustufe (Koordinatensystem, Zeichenelemente, Vektoren).
> Vektorfelder mit Feldlinien, Potentiale mit Äquipotentiallinien und die Eingabe von Vektoren durch Schüler folgen.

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

Feldvektoren mit vorgegebenem Maßstab (Achsen in cm, Feldstärke in V/m):
```
x:-4cm,4cm;y:-3cm,3cm;vscale=E:500'V/m';point(0cm,0cm,"Q",color=red);
vecp(2cm,0cm,E1,0,tex="\vec E_1",color=red);vecp(0cm,2cm,E1,90,color=red)
```
