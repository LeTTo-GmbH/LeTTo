# Schaltungen im Browser (Wsr1, Gsr1, Dsr1, Elektronik1, Zp1)
Die Plugins **Wsr1**, **Gsr1**, **Dsr1**, **Elektronik1** und **Zp1** sind die nächste Generation der Schaltungs-Plugins
[Wsr](../Wsr/index.md), [Gsr](../Gsr/index.md), [Dsr](../Dsr/index.md) und Elektronik. Sie rechnen genau wie die bisherigen
Plugins – gleiche Konfiguration, gleiche Variablen, gleiche Maxima-Befehle –, zeichnen die Bilder aber **im Browser**.
Das Bild für Druck und PDF zeichnet derselbe Programmcode am Server.

Eine bestehende Frage lässt sich umstellen, indem man im Plugin den Typ (z. B. von *Wsr* auf *Wsr1*) ändert.
Der Definitionsstring bleibt gleich. Die bisherigen Plugins bleiben unverändert erhalten.

siehe auch: [Plugins](../index.md), [EasyPlot](../EasyPlot/index.md), [Vect](../Vect/index.md)

## Stil

| Angabe | Wirkung | Beispiel |
|---|---|---|
| `stil=modern` | Standard: geglättete Linien, schlanke Pfeile, TeX-Beschriftung | `U,R1,R2;stil=modern` |
| `stil=alt` | Bild wie bisher (pixelgleich zum alten Plugin) | `[PIG plugin1 "S W;stil=alt"/]` |
| `unitstyle=slash` | Einheit an den Achsen der Diagramme als *U/V* statt *U in V* (Standard: `unitstyle=in`) | `R1+C1;unitstyle=slash` |

Der Stil kann in der Konfiguration (gilt für alle Bilder) oder im PIG-Tag (nur dieses Bild) angegeben werden; `style=` ist gleichwertig.

## Mehrzeilige Konfiguration
Ein Zeilenumbruch wirkt wie `;`. Leerzeilen und Zeilen, die mit `//` beginnen, werden ignoriert.

```text
U,R1+S1,C1
// Schalter zweimal betätigen
switch(K1, 0, 2ms)
rotate(C1, 90)
```

## Layout anpassen
Die Schaltung wird weiterhin automatisch angeordnet. Mit den folgenden Befehlen wird das Layout angepasst.
`X` ist der Name eines Bauteils (z. B. `R1`) oder `#n` (n-tes Element in Zeichenreihenfolge, auch Serien- und Parallelzweige).

| Befehl | Wirkung |
|---|---|
| `move(X, dx, dy)` | um dx, dy Rasterschritte verschieben, Leitungen werden mitgeführt |
| `rotate(X, 90)`, `rotate(X, -90)` | Bauteil drehen |
| `mirror(X)` | spiegeln (Beschriftung, Pfeile, Reihenfolge paralleler Zweige) |
| `label(X, top)` (`bottom`, `left`, `right`, `off`, `on`) | Lage oder Ausblenden der Beschriftung |
| `value(X, off)` | Wert ausblenden (`on` zeigt ihn) |
| `color(X, red)` | Farbe (Name oder `#rrggbb`) |
| `arrows(X, off)` | Spannungs- und Strompfeile des Bauteils |
| `rotate=90`, `rotate=-90` | ganzes Bild drehen |
| `arrows=off` | alle Pfeile ausblenden |
| `grid` | Raster einblenden (Hilfe beim Anordnen) |

Bei Dsr1 und Elektronik1 wirken nur `rotate=`, `grid` und `stil=` für das ganze Bild; die Befehle für ein einzelnes Bauteil
(`move`, `rotate(X, …)`, `mirror`, `label`, `value`, `color`, `arrows`) haben dort keine Wirkung. In Brücken wirken `dy` und das Drehen nicht.
Unbekannte Namen oder Winkel erscheinen als Warnung unter der Vorschau.

## Bauteile umbenennen
`U,R1,C1;R1:RV` zeigt den Widerstand als R_V. In derselben Konfiguration und in den Bildern gelten der alte und der neue Name
(`UR1` oder `URV`), auch vor oder nach dem Umbenennen. Der Wert in den Datensätzen heißt weiter `R1`.
Bei Elektronik1 ist das Umbenennen auch in der Klammer möglich: `OPVI(R1:RE,R2)`.

## Zeichenelemente
`text`, `circle`, `rect`, `loop` usw. (wie beim [Plot-Plugin](../Plot/index.md)) können nach einem `;` im PIG-Tag stehen.
Im Schaltbild gilt das Raster der Schaltung (Ursprung links unten, 1 Einheit = 1 Rasterschritt), in den Diagrammen gelten
die Achsen: im Bode-Diagramm Frequenz und dB bzw. Grad, z. B. `bode UC1,B;text(100,-10,tex='A')`.
Texte im PIG-Tag in einfache Hochkommas setzen (`tex='I'`), ein doppeltes Hochkomma beendet den Parameter.

## Konfigurationsdialog
Über der Vorschau erscheinen Leisten, die die Befehle oben in die Konfiguration schreiben:
* **Bild:** drehen, Raster, Pfeile, Stil.
* **Bauteil** (nach Anklicken, gestrichelt markiert): übergeordneter Zweig, verschieben (auch mit den Pfeiltasten oder
  durch Ziehen), drehen, spiegeln, Beschriftung, Wert, Pfeile, Farbe, zurücksetzen.
* **Baukasten:** Schaltung per Mausklick aufbauen – Bauteil wählen und in Serie oder parallel zum gewählten Element
  einfügen, als neue Stufe anhängen oder das gewählte Element löschen. Der Schaltungsstring wird in die erste Zeile der
  Konfiguration geschrieben. Neue Bauteile erhalten den nächsten freien Namen (R3, C1 …); ändern lassen sich nur Bauteile,
  deren Name genau einmal in der Schaltung steht. Den Baukasten gibt es bei Wsr, Gsr und Zp.

## Bode-Diagramm, Ortskurve und Zeigerdiagramm
Im Stil modern zeichnet [EasyPlot](../EasyPlot/index.md) Bode-Diagramm und Ortskurve, [Vect](../Vect/index.md) das
Zeigerdiagramm (zoomen, verschieben, messen). Bode-Diagramm und Ortskurve gibt es bei Wsr1, Zp1 und Elektronik1,
das Zeigerdiagramm bei Wsr1, Zp1 und Dsr1.

| Angabe | Dargestellt wird |
|---|---|
| `bode UR1` (Wsr1) | UR1 bezogen auf die Eingangsspannung; ohne Namen oder mit `Ua` die Ausgangsspannung |
| `bode UR1` (Zp1) | UR1 bezogen auf die Gesamtspannung |
| `bode IR1` (Zp1) | IR1 bezogen auf den Gesamtstrom (Stromteiler). In einer Serienschaltung ist das immer 1 (0 dB). |
| `bode Ua` (Elektronik1) | Ua oder die Spannung an einem Bauteil bezogen auf Ue; Ströme sind nicht möglich |

Für `ok` (Ortskurve) gilt dasselbe. Bei Elektronik1 und Dsr1 gibt es diese Diagramme nur im Stil modern.

Beim Zeigerdiagramm von Dsr1 kommen die Quellen aus den Datensätzen `UQ1`, `UQ2`, `UQ3` (komplex). Ist nur `UQ1` bekannt, gilt ein
symmetrisches Netz mit dieser Spannung, ohne Wert eines mit 230 V. Gezeichnet werden die Zeiger der
Bauteile; `zd UI,US,IN` ergänzt weitere Größen, `zd P(U1,U2,U3,U12,US)` zeichnet nur die genannten.

Nach einem `;` im PIG-Tag kann eine Eingabe des Schülers angegeben werden;
das Eingabeelement der Teilfrage muss dann auf **Plugin** stehen. Beurteilt wird die Eingabe, wenn diese Angaben (z. B.
`zd UI;input=zd`) als Parameter des Plugins in der Teilfrage eingetragen sind; ein PIG-Tag im Text zeigt nur das Bild.

| Angabe | Eingabe | Beispiel |
|---|---|---|
| `input=bodeasym` | Asymptotenzug im Bode-Diagramm | `[PIG plugin1 "bode UC1,B;input=bodeasym"/]` |
| `input=sketch` | Verlauf skizzieren | `[PIG plugin1 "bode UC1,W;input=sketch"/]` |
| `input=zd` | alle Zeiger außer dem Bezugszeiger einzeichnen | `[PIG plugin1 "zd UI;input=zd"/]` |
| `input=zd(UR1,IC1)` | nur diese Zeiger, die anderen sind vorgegeben | `[PIG plugin1 "zd UI;input=zd(UR1,IC1);bezug=UQ1"/]` |

Das Zeigerdiagramm liegt in der komplexen Ebene (waagrecht Re, senkrecht Im). Die Skala der Spannungen steht links und
unten, die der Ströme rechts und oben. Mit Umschalt+Mausrad (oder `U+` / `U−`) werden nur die Spannungen gezoomt, mit
Strg+Mausrad (oder `I+` / `I−`) nur die Ströme, mit dem Mausrad allein beide.

Beim Zeigerdiagramm werden Richtung und Länge der Zeiger bewertet, nicht ihr Ort. 
Bei `input=sketch` und `input=bodeasym` wird die gesuchte Kurve automatisch ausgeblendet, mit `hide=G` auch bei anderen Eingaben.
Prozent-Toleranzen gelten im Bild: auf logarithmischen Achsen und dB-Achsen bedeuten 5 % denselben Abstand wie auf linearen Achsen.
Im Zeigerdiagramm blendet `noscale` die Skalen aus, `nolegend` alle Namen und `UR1?` nur den Namen dieses Zeigers; `UR1/` und `S=`
wirken nur bei `stil=alt`. Weitere EasyPlot-Optionen (`score=`, `zoom=` …) werden weitergegeben.

## Zeitverlauf – Schaltvorgänge (Gsr1)
Gsr1 berechnet Ein- und Ausschaltvorgänge linearer Schaltungen mit Schaltern: RC, RL und RLC (schwingend, aperiodisch,
aperiodischer Grenzfall), auch mit mehreren Schaltzeitpunkten. Nichtlineare Bauteile (Diode, Lampe, NTC …) sind nicht erlaubt.
Gerechnet wird direkt im Plugin, ohne Maxima. Den Zeitverlauf gibt es nur im neuen Stil, `stil=alt` hat darauf keine Wirkung.

| Angabe | Wirkung |
|---|---|
| `switch(K1, 0, 2ms, 5ms)` | in der Konfiguration: Schaltzeitpunkte des Schalters K1 (die Schalter heißen K1, K2 …). Jeder Zeitpunkt schaltet um; Schließer sind anfangs offen, Öffner geschlossen. Ohne `switch` schalten alle Schalter bei t = 0. |
| `[PIG plugin1 "t UC1,IC1"/]` | Verläufe als Diagramm; Spannungen und Ströme auf eigener Achse. Ohne Größen: Spannungen der Kondensatoren und Ströme der Spulen. |
| `[PIG plugin1 "t UC1,von=-1ms,bis=10ms"/]` | Zeitbereich vorgeben (sonst automatisch bis etwa 5·τ) |
| `[PIG plugin1 "t UC1,UR1;input=sketch"/]` | Der Schüler skizziert die **erste** Größe (sie wird nicht angezeigt); weitere Größen derselben Einheit bleiben als Hilfe sichtbar. Bewertung wie die Skizze bei [EasyPlot](../EasyPlot/index.md#schülereingaben-und-beurteilung). |
| `[PIG plugin1 "t UC1;input=point"/]` | Punkt markieren, ebenso `vline`, `hline` und `interval`. Beurteilt wird mit der Lösung der Teilfrage. |

### Rechenfunktionen in Formeln

| Formel | Ergebnis |
|---|---|
| `plugin("Plugin1","tau")` | Zeitkonstante nach dem ersten Schaltzeitpunkt (bei RLC die größere) |
| `plugin("Plugin1","tau", 2)` | Zeitkonstante nach dem zweiten Schaltzeitpunkt |
| `plugin("Plugin1","UC1", 2ms)` | Wert zum Zeitpunkt t |
| `plugin("Plugin1","UC1", "inf")` | Endwert |
| `plugin("Plugin1","UC1", "0-")`, `plugin("Plugin1","UC1", "0+")` | Wert unmittelbar vor bzw. nach dem ersten Schalten |
| `plugin("Plugin1","UC1")` | Verlauf als Funktion von t |

Die Werte der Bauteile kommen aus den Variablen der Frage; fehlt eine Variable, gilt ein Fixwert der Konfiguration.
In Maxima-Berechnungen liefern diese Funktionen kein Ergebnis.
