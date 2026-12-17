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

## Zusätzliche Parameter
Alle Parameter von [Plot](../Plot/index.md) gelten weiter. Dazu kommen:

| Parameter | Beschreibung | Beispiel |
|---|---|---|
| `xy` (oder `kartesisch`) | Kartesisches Koordinatensystem: beide Achsen gleichberechtigt, standardmäßig 1:1. Zwei Einheiten werden über Farben und Legende unterschieden. | `f(x):=x^2;xy` |
| `zoom=on`, `off`, `x`, `y`, `xy` | Zoomen und Verschieben ein- oder ausschalten oder nur in eine Richtung erlauben. Standard: `on` | `zoom=x` |
| `zoom=a..b` | Grenzen des Zoomfaktors bezogen auf die Startansicht: `a` ist der kleinste sichtbare Ausschnitt (0.1 = zehnfach vergrößert), `b` der größte (10 = zehnfach verkleinert). Standard: `0.1..10` | `zoom=0.5..4` |
| Achse `...,zoom=von..bis` | Bereich einer Achse, der beim Zoomen und Verschieben nicht verlassen werden darf, mit Einheit | `t:0s,10ms,zoom=0s..100ms` |
| `scale2=axis` oder `legend` | Zweite Einheit in der komplexen Ebene bzw. bei `xy`: eigene Skala rechts und oben (`axis`, Standard) oder Maßstab in der Legende (`legend`) | `scale2=legend` |
| `equal=on` oder `off` | Maßstab 1:1 ein- oder ausschalten. Standard: `on` bei `xy` und Ortskurve, sonst `off` | `equal=off` |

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

## Technischer Hintergrund
* Der Server entfernt aus allen Definitionen die Einheiten und überträgt ein einheitenfreies Modell (Formeln als
  Syntaxbaum, Achsen mit Einheiten zur Anzeige) im PluginDto. Das JavaScript `easyplotScript.js` zeichnet daraus
  das Bild auf einem Canvas.
* Für Druck, PDF und Vorschaubilder führt der Server dasselbe JavaScript mit GraalJS aus.

[Plugins](../index.md)
