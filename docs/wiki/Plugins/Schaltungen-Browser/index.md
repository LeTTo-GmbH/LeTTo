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

Bei Dsr1 und Elektronik1 wirken nur `rotate=`, `grid` und `stil=`. In Brücken wirken `dy` und das Drehen nicht.
Unbekannte Namen oder Winkel erscheinen als Warnung unter der Vorschau.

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
Zeigerdiagramm (zoomen, verschieben, messen). Nach einem `;` im PIG-Tag kann eine Eingabe des Schülers angegeben werden;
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

Beim Zeigerdiagramm werden Richtung und Länge der Zeiger bewertet, nicht ihr Ort. Weitere EasyPlot-Optionen (`score=`, `zoom=` …) werden weitergegeben.

## Zeitverlauf – Schaltvorgänge (Gsr1)
Gsr1 berechnet Ein- und Ausschaltvorgänge linearer Schaltungen mit Schaltern: RC, RL und RLC (schwingend, aperiodisch,
aperiodischer Grenzfall), auch mit mehreren Schaltzeitpunkten. Nichtlineare Bauteile (Diode, Lampe, NTC …) sind nicht erlaubt.
Gerechnet wird direkt im Plugin, ohne Maxima.

| Angabe | Wirkung |
|---|---|
| `switch(K1, 0, 2ms, 5ms)` | in der Konfiguration: Schaltzeitpunkte des Schalters K1 (die Schalter heißen K1, K2 …). Jeder Zeitpunkt schaltet um; Schließer sind anfangs offen, Öffner geschlossen. Ohne `switch` schalten alle Schalter bei t = 0. |
| `[PIG plugin1 "t UC1,IC1"/]` | Verläufe als Diagramm; Spannungen und Ströme auf eigener Achse. Ohne Größen: Spannungen der Kondensatoren und Ströme der Spulen. |
| `[PIG plugin1 "t UC1,von=-1ms,bis=10ms"/]` | Zeitbereich vorgeben (sonst automatisch bis etwa 5·τ) |
| `[PIG plugin1 "t UC1,UR1;input=sketch"/]` | Der Schüler skizziert die **erste** Größe (sie wird nicht angezeigt); weitere Größen derselben Einheit bleiben als Hilfe sichtbar. Bewertung wie die Skizze bei [EasyPlot](../EasyPlot/index.md#schülereingaben-und-beurteilung). |

### Rechenfunktionen in Formeln
| Formel | Ergebnis |
|---|---|
| `Plugin1("tau")` | Zeitkonstante nach dem ersten Schaltzeitpunkt (bei RLC die größere) |
| `Plugin1("tau", 2)` | Zeitkonstante nach dem zweiten Schaltzeitpunkt |
| `Plugin1("UC1", 2ms)` | Wert zum Zeitpunkt t |
| `Plugin1("UC1", "inf")` | Endwert |
| `Plugin1("UC1", "0-")`, `Plugin1("UC1", "0+")` | Wert unmittelbar vor bzw. nach dem ersten Schalten |
| `Plugin1("UC1")` | Verlauf als Funktion von t |

Die Werte der Bauteile kommen aus den Variablen der Frage; fehlt eine Variable, gilt ein Fixwert der Konfiguration.
In Maxima-Berechnungen liefern diese Funktionen kein Ergebnis.
