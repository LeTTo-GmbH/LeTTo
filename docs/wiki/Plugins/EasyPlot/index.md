# EasyPlot
EasyPlot zeichnet Funktionsgraphen, Bodediagramme, Ortskurven und kartesische Diagramme **im Browser**.
Die Konfiguration entspricht weitgehend dem Plugin [Plot](../Plot/index.md): Funktionen, Achsen, Zeichenelemente,
Füllungen und Schülereingaben werden gleich angegeben. Neu ist, dass Schüler das Koordinatensystem **zoomen und
verschieben** können. Eingaben bleiben dabei an der richtigen Stelle, weil sie in Achsenwerten und nicht in Pixeln
gespeichert werden.

<img src="beispiel-sinus.png" width="300" alt="Spannung und Strom mit zwei Einheiten"> <img src="beispiel-bode.png" width="300" alt="Bodediagramm">
<img src="beispiel-ortskurve.png" width="300" alt="Ortskurve"> <img src="beispiel-xy.png" width="300" alt="xy-Diagramm mit Zeichenelementen">

## Wann EasyPlot, wann Plot?
* **EasyPlot** für neue Fragen, bei denen Schüler im Diagramm genauer hinsehen sollen (zoomen, verschieben) oder
  bei denen das Diagramm auf dem Handy gut lesbar sein soll. Die Grafik ist auf jedem Bildschirm scharf.
* **Plot** bleibt unverändert. Bestehende Fragen werden nicht umgestellt. Plot ist nötig, wenn mehr als zwei
  vertikale Achsen gebraucht werden.

Eine Frage lässt sich umstellen, indem man im Plugin den Typ von *Plot* auf *EasyPlot* ändert. Der Definitionsstring
bleibt gleich.

## Unterschiede zu Plot

| Thema | EasyPlot |
|---|---|
| Zeichnen | im Browser. Das Bild für Druck und PDF zeichnet derselbe Programmcode am Server. |
| Achsen | höchstens **eine horizontale und zwei vertikale Achsen**; bei `xy` und bei der Ortskurve zwei horizontale. Die zweite Achse steht rechts bzw. oben und hat die Farbe ihrer Funktion. |
| dritte Einheit | Eine Funktion mit einer weiteren Einheit wird weggelassen. Im Konfigurationsdialog steht dazu eine Warnung. |
| Achsenzahlen | Die Vorsätze (m, k, M ...) passen sich beim Zoomen automatisch an. Mit `eh=` an der Achse bleibt die Einheit fest. |
| Maßstab | Komplexe Ebene (Ortskurve) und `xy` sind standardmäßig 1:1 gezeichnet (`equal=off` schaltet das ab). |
| Formeln | Der Browser rechnet ohne Einheiten in SI-Werten und zeigt die Einheiten an den Achsen an. Funktionen, die der Browser nicht berechnen kann (z. B. Maxima-Funktionen), tastet der Server ab. |
| Sprache | Anzeigen im Bild (Maßstab, Hinweise, Warnungen) erscheinen in der Sprache des Browsers (Deutsch, Englisch, Französisch, Spanisch). |

## Bedienung
* **Mausrad**: zoomen an der Mausposition, mit **Strg** nur waagrecht, mit **Alt** nur senkrecht.
* **Ziehen**: verschieben. Ist eine Eingabe aktiv (Punkte, Linien ...), wird mit gedrückter **Umschalttaste** oder mit der mittleren Maustaste verschoben.
* **Touch**: mit zwei Fingern zoomen und verschieben.
* Knöpfe rechts unten (erscheinen, wenn die Maus über dem Bild ist): **+** vergrößern, **−** verkleinern, **Haus** zurück zur Startansicht.
* Im Bodediagramm zoomen Betrag und Winkel gemeinsam.
* **Eingaben bearbeiten**: Punkte und Linien mit der Maus verschieben, mit **Rechtsklick** oder **langem Drücken** (Touch)
  löschen, mit **Strg+Z** oder dem Pfeil-Knopf links oben rückgängig machen (bis zu 50 Schritte).

## Zusätzliche Parameter
Alle Parameter von [Plot](../Plot/index.md) gelten weiter. Dazu kommen:

| Parameter | Beschreibung | Beispiel |
|---|---|---|
| `xy` (oder `kartesisch`) | Kartesisches Koordinatensystem: beide Achsen gleichberechtigt, standardmäßig 1:1. Zwei Einheiten werden über Farben und Legende unterschieden. | `f(x):=x^2;xy` |
| `unitstyle=in` oder `slash` | Schreibweise der Einheit an den Achsen: *U in V* (`in`, Standard) oder *U/V* (`slash`) | `unitstyle=slash` |
| `komplex` | Komplexe Ebene für Zeigerdiagramme mit den Achsen Re und Im und getrennt zoombaren Skalen für zwei Größen, siehe [Vect](../Vect/index.md#zeigerdiagramme) | `komplex;x:-10V,10V;y:-10V,10V` |
| `zoom=on`, `off`, `x`, `y`, `xy` | Zoomen und Verschieben ein- oder ausschalten oder nur in eine Richtung erlauben. Standard: `on` | `zoom=x` |
| `zoom=a..b` | Grenzen des Zoomfaktors bezogen auf die Startansicht: `a` ist der kleinste sichtbare Ausschnitt (0.1 = zehnfach vergrößert), `b` der größte (10 = zehnfach verkleinert). Standard: `0.1..10` | `zoom=0.5..4` |
| Achse `...,zoom=von..bis` | Bereich einer Achse, der beim Zoomen und Verschieben nicht verlassen werden darf, mit Einheit | `t:0s,10ms,zoom=0s..100ms` |
| `scale2=axis` oder `legend` | Zweite Einheit in der komplexen Ebene bzw. bei `xy`: eigene Skala rechts und oben (`axis`, Standard) oder Maßstab in der Legende (`legend`) | `scale2=legend` |
| `tools=measure,circle,line,point,rect,polyline,polygon` oder `tools=all` | Werkzeugleiste für [Hilfskonstruktionen](#hilfskonstruktionen) des Schülers | `tools=line,circle,measure` |
| `equal=on` oder `off` | Maßstab 1:1 ein- oder ausschalten. Standard: `on` bei `xy` und Ortskurve, sonst `off` | `equal=off` |
| `hide=f` (auch `hide=f,g`) | Die Funktion legt nur ihre Achse fest und wird weder gezeichnet noch in der Legende gezeigt; ihr Ausdruck wird nicht an den Browser geschickt. Gedacht für `input=sketch`, wenn die Achse der gesuchten Funktion gebraucht wird. | `u(t):=10V*sin(314Hz*t);hide=u;input=sketch` |

### Punkte und Vektoren als Vektor angeben

In allen Zeichenelementen kann ein Punkt oder Vektor, der sonst mit zwei Werten `x,y` angegeben wird, auch als
Vektor `[x,y]` oder als Variable mit einem solchen Vektor geschrieben werden, z. B. mit `A:[0,0]` und `B:[4,2]` aus
der Berechnung:

| statt | geht auch |
|---|---|
| `rect(0,0,4,2)` | `rect(A,B)` oder `rect([0,0],[4,2])` |
| `circle(1,2,r)` | `circle(M,r)` |
| `line(0,0,4,2)`, `arrow(...)`, `dimension(...)` | `line(A,B)`, `arrow(A,[4,2])` |
| `point(1,2,"P")`, `text(1,2,"P")` | `point(P,"P")`, `text(P,"P")` |
| `vec(x0,y0,vx,vy)` | `vec(P,F)` |

Das gilt für `circle`, `oval`, `rect`, `rectc`, `line`, `arrow`, `dimension`, `hdimension`, `vdimension`, `rdimension`,
`text`, `point`, `drawpoint`, `arc`, `loop`, `image`, `legend`, `vec`, `vecp`, `odot`, `otimes`, für die Bausteine der
Vektorfelder (`charge(E,P,Q)`, `fvec(E,P)`) und für die Eingabe `ivec`/`ivecp`. Die Koordinaten dürfen auch von
Animationsparametern abhängen (`point([2*cos(phi),2*sin(phi)])`). `point(name)` mit dem Namen einer Plot-Funktion
schaltet wie bisher deren Darstellung auf Punkte; `vect(f)`, `line(f)` und `polyline(f)` mit einem Namen bleiben
ebenfalls unverändert.

## Beispiele

| Darstellung | Definition (Datensatz) |
|---|---|
| Spannung und Strom mit zwei Einheiten | `u(t):U*sin(w*t);i(t):I*cos(w*t);t:0s,40ms;u:-400V,400V;i:-3A,3A` (U=325V, w=314.159Hz, I=2A) |
| Bodediagramm | `G(s):1/(1+s*R*C);bode;f:1Hz,100kHz` (R=1kOhm, C=1uF) |
| Ortskurve | `Z(w):R+1/(i*w*C);ortskurve;w:10,100000;ReZ:-50,250;ImZ:-200,50` (R=100, C=10uF) |
| xy mit Zeichenelementen | `f(x):x^2-2;g(x):2*sin(x);x:-4,4;y:-3,6;xy;circle(0,0,1,color=blue);arrow(-3,-2,3,4);fill:f-g,color=green` |
| Zoom nur waagrecht, Zeitachse begrenzt | `u(t):U*sin(w*t);t:0s,20ms,zoom=0s..100ms;zoom=x` |

## Schülereingaben und Beurteilung
Eingaben (`input=point`, `points`, `line`, `lines`, `polyline`, `measure`, Multiple Choice ...) und die Beurteilung
funktionieren wie bei [Plot](../Plot/index.md) bzw. [Plugin Input Mode](../PluginInputMode/index.md).
Die eingegebenen Werte werden in den Einheiten der Achsen gespeichert und sind deshalb vom Zoom unabhängig.

### Zusätzliche Eingabearten
Die richtige Lösung steht im Lösungsfeld der Teilfrage. Die Toleranz der Teilfrage gilt relativ zum Achsenbereich
(bzw. absolut in der Einheit der Achse). Komplexe Zahlen werden mit `%i` geschrieben.

| Parameter | Eingabe | Lösung (Beispiel) | Beurteilung |
|---|---|---|---|
| `input=phasor` | Zeiger vom Ursprung: Spitze setzen | `[3+4*%i, 2-%i]` oder `[[3,4],[2,-1]]` | jeder Zeiger muss getroffen sein, Reihenfolge egal |
| `input=phasorchain` | Zeigerkette: jeder Zeiger beginnt an der Spitze des vorigen, die Summe wird strichliert gezeigt | `[1V+2V*%i, 3V-1V*%i]` | Reihenfolge zählt |
| `input=circle` | ein Kreis aus zwei Punkten: Mittelpunkt und Punkt am Kreis; ein neuer Kreis ersetzt den alten | `[mx,my,r]` | Mittelpunkt und Radius |
| `input=circles` | mehrere Kreise, jeder aus Mittelpunkt und Punkt am Kreis | `[[mx,my,r], ...]` | Mittelpunkt und Radius, Reihenfolge egal |
| `input=interval` | Bereiche auf der waagrechten Achse: Anfang setzen, Ende ziehen | `[[2ms,5ms], ...]` | Grenzen, Reihenfolge egal |
| `input=sketch` | Graph frei skizzieren; Übermalen ersetzt die Skizze im übermalten Bereich | `x^2-1` oder `y=x^2-1` | anteilig, siehe unten |
| `input=bodeasym` | Asymptotenzug im Betragsdiagramm (`bode`): Knickpunkte setzen, Steigungen rasten auf Vielfache von 20 dB/Dekade ein und werden angezeigt | Matrix der Knickpunkte `[[1Hz,0],[159Hz,0],[100kHz,-56]]` (Pegel in dB) oder die Übertragungsfunktion `1/(1+s/1000)` | Knickfrequenzen, Steigungen und Pegel |
| `input=anim` | Schieberegler einstellen (siehe [Animation](#animation)) | ein Wert `1.5`, bei mehreren Reglern ein Vektor `[5ms, 1.5]` in der Reihenfolge der Regler | alle Werte innerhalb der Toleranz (relativ zum Bereich des Reglers) |
| `score=streng` | | | nur volle oder keine Punkte |

**Skizze:** Geprüft wird an 400 Stellen über den Bereich der waagrechten Achse, ob die Skizze im Toleranzschlauch um die
richtige Funktion liegt (bei steilen Stellen zählt auch der waagrechte Abstand). Stellen, an denen die Funktion außerhalb
des Bildes liegt, zählen nicht. Ab 90 % gibt es volle Punkte, unter 50 % keine, dazwischen linear anteilig.

**Bode-Asymptoten:** Steht im Lösungsfeld eine gebrochen rationale Übertragungsfunktion G(s), wird der Asymptotenzug aus
ihren Polen und Nullstellen berechnet (je ±20 dB/Dekade, konjugiert komplexe Paare ±40 dB/Dekade). Ist die Frequenzachse `f`,
liegt der Knick bei f = ω/2π. Eine Matrix gibt die Knickpunkte direkt vor. Die Knickfrequenzen dürfen um die Toleranz
(bezogen auf die Zahl der Dekaden der Achse, mindestens 0,02 Dekaden) abweichen, Steigungen um 5 dB/Dekade.

Beispiel: `G(s):1/(1+s*R*C);bode;f:1Hz,100kHz;input=bodeasym` mit der Lösung `1/(1+s*R*C)`.

## Hilfskonstruktionen
Mit `tools=` erscheint über dem Bild eine Werkzeugleiste, mit der der Schüler messen und Hilfskonstruktionen zeichnen
kann. Sie sind **türkis, dünn und strichliert** und haben offene Punkte; die Lösungseingabe ist durchgezogen und hat die
Farbe von `inputcolor`. Hilfskonstruktionen werden **nicht gespeichert** und **zählen nicht für die Beurteilung**: Nach
dem Prüfen oder einem Seitenwechsel sind sie weg.

| Werkzeug | Bedienung |
|---|---|
| `measure` | Abstand messen: zwei Punkte. Die Länge bleibt am Maß stehen; haben die Achsen verschiedene Einheiten, stehen dort Δx und Δy. |
| `line` | Gerade durch zwei Punkte |
| `circle` | Kreis aus Mittelpunkt und Punkt am Kreis |
| `point` | einzelner Punkt |
| `rect` | Rechteck aus zwei gegenüberliegenden Ecken |
| `polyline` | Linienzug: Punkte anklicken, Doppelklick beendet |
| `polygon` | Polygon: Punkte anklicken, Doppelklick oder Klick auf den ersten Punkt beendet |
| `all` | alle Werkzeuge |

* **Lösung** schaltet zurück zur Eingabe der Lösung. Am Anfang ist die Lösungseingabe eingeschaltet.
* **Verschieben** (Pfeilkreuz) bewegt Hilfskonstruktionen an ihren Punkten oder als Ganzes, daneben das ganze Bild.
* Zwei Punkte kann man anklicken oder ziehen. Neue Punkte rasten auf vorhandene Punkte ein.
* **Löschen**: Rechtsklick oder langes Drücken auf die Konstruktion, alle mit dem Papierkorb. **Strg+Z** macht rückgängig.
* `tools=` geht auch ohne Eingabe (`input=off`), zum Beispiel nur zum Messen in einem Diagramm.

Beispiel: `x:-5,5;y:-5,5;xy;input=point;tools=line,circle,measure`

## Animation
Mit `anim=name:von,bis,...` wird ein Animationsparameter definiert, höchstens 5 je Bild. Der Name ist in Funktionen und
Zeichenelementen eine Variable (er wird nicht als Datensatz angelegt). Unter dem Bild erscheint je Parameter ein
Schieberegler mit Wertanzeige und eigenem Abspielknopf; alle Regler kann der Schüler bedienen. Am Anfang steht die
Animation beim Startwert. Druck, PDF und Vorschaubilder zeigen das Bild beim Bildwert.
Auch Namen mathematischer Konstanten wie `e`, `pi` oder `g` sind als Parameter möglich; sie gelten dann in allen
Formeln des Bildes als Parameter und nicht mehr als Konstante.

| Angabe | Beschreibung | Standard |
|---|---|---|
| `von,bis` | Bereich des Reglers, mit Einheit (angezeigt wird die Einheit von `bis`) | – |
| `dauer=` | Abspieldauer von Anfang bis Ende | `4s` |
| `schritt=` | Raster des Reglers | stufenlos |
| `start=` | Startwert im Browser | `von` |
| `bild=` | Wert für Druck und PDF | `start` |
| `modus=` | `loop` (von vorne), `pendel` (hin und her), `einmal` | `loop` |
| `text=` | Beschriftung des Reglers | Name |
| `eingabe` | Regler gehört bei `input=anim` zur Eingabe (ohne Markierung zählen alle Regler) | – |

Beispiele:

| Darstellung | Definition |
|---|---|
| Punkt läuft auf der Sinuskurve | `u(t):U*sin(w*t);t:0s,40ms;u:-400V,400V;anim=tau:0s,40ms,dauer=6s,text=t;point(tau,U*sin(w*tau),color=red);line(tau,-400V,tau,400V,color=red)` |
| Rotierender Zeiger mit veränderlicher Länge | `x:-2,2;y:-2,2;xy;anim=phi:0,2*pi,text=φ;anim=r:0.5,1.5,start=1,modus=pendel;circle(0,0,r);arrow(0,0,r*cos(phi),r*sin(phi))` |
| Parameter einstellen lassen | `f(x):a*x^2;x:-3,3;y:-5,5;anim=a:-2,2,schritt=0.1,start=-1;input=anim` mit der Lösung `1` |

Formeln, die der Browser nicht berechnen kann (z. B. Maxima-Funktionen), werden
beim Bildwert abgetastet und bewegen sich nicht; der Konfigurationsdialog zeigt dazu eine Warnung.

## Technischer Hintergrund
* Der Server entfernt aus allen Definitionen die Einheiten und überträgt ein einheitenfreies Modell (Formeln als
  Syntaxbaum, Achsen mit Einheiten zur Anzeige) im PluginDto. Das JavaScript `easyplotScript.js` zeichnet daraus
  das Bild auf einem Canvas.
* Für Druck, PDF und Vorschaubilder führt der Server dasselbe JavaScript mit GraalJS aus.

[Plugins](../index.md)
