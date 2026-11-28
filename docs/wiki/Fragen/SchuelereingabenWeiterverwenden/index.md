# Schülereingaben in der Angabe weiterverwenden

Bei Mehrfachberechnungsfragen kann die **Angabe einer Teilfrage mit den Eingaben der Schülerinnen und Schüler aus
anderen Teilfragen** berechnet werden. Damit rechnet nicht nur die [Folgefehlerbehandlung](../Folgefehlerbehandlung/index.md)
mit den eigenen Zwischenergebnissen weiter, sondern auch der Angabetext, Formeln in geschwungenen Klammern und
Plugins wie das [Plot-Plugin](../../Plugins/Plot/index.md) zeigen die eigenen Werte an – zum Beispiel ein Bodediagramm aus der
selbst berechneten Übertragungsfunktion oder eine selbst gezeichnete Kurve in einem zweiten Diagramm.

Die Funktion gibt es in der **LeTTo-App** (Test, Aktivität und Fragen-Vorschau der Lehrperson).

## So sieht es für Schülerinnen und Schüler aus

Hängt die Angabe einer Teilfrage von Eingaben anderer Teilfragen ab, steht am Anfang dieser Teilfrage (oder an der
Stelle, die der Fragenautor mit [`[INP]`](#position-des-buttons-tag-inp) festlegt) der Button
**„Angabe mit meinen Eingaben aktualisieren“**. Solange die benötigten Eingaben fehlen, steht an ihrer Stelle ein **?**.

<img src="bode-vorher.png" style="width:700px">

Nach dem Klick wird nur diese Teilfrage mit den eigenen Eingaben neu berechnet. Die Eingaben bleiben stehen, es wird
nichts gespeichert oder beurteilt.

<img src="bode-nachher.png" style="width:700px">

* Neu berechnet wird **nur nach Klick** auf den Button, nicht bei jeder Eingabe.
* Frühere Eingaben dürfen jederzeit geändert werden; danach erneut auf den Button klicken.
* **Falsche, aber gültige** Eingaben werden verwendet (es wird mit dem eigenen Wert weitergerechnet).
* **Fehlende oder ungültige** Eingaben (Syntaxfehler, falsche Einheit) ergeben den Platzhalter **?**. Hängt ein Plugin
  im Angabetext von einer fehlenden Eingabe ab, wird statt des Plugins ebenfalls **?** angezeigt.
* Der Tooltip des Buttons nennt die Teilfragen, deren Eingaben verwendet werden.

## Für Fragenautoren: Eingaben ansprechen

Die Eingabe einer Teilfrage steht unter ihrem **Namen** zur Verfügung – `Q0`, `Q1`, `Q2`, … wie in der
[Folgefehlerbehandlung](../Folgefehlerbehandlung/index.md). Sie kann verwendet werden

| Wo | Beispiel |
|----|----------|
| im Angabetext in geschwungenen Klammern | `$I_2 = {=U2/Q0}$` |
| im Maxima-Feld | `I2: U2/Q0` und im Angabetext `{=I2}` |
| in den Parametern eines Plugins | Maxima `Gs: Q1/(1+s/Q0)`, Plugin `G(s):=Gs;bode;s:wmin,wmax` |

Die Eingabe einer **Plugin-Teilfrage** (zB. ein im Plot-Plugin gezeichneter Linienzug) steht ebenso unter dem Namen
der Teilfrage zur Verfügung und kann in einem anderen Plugin dargestellt werden (siehe Beispiel C).

LeTTo erkennt selbst, welche Teilfrage von welchen Eingaben abhängt: Verwendet werden die Ausdrücke in geschwungenen
Klammern und die Plugin-Tags im Text **vor** dem Platzhalter `[Qx]` der Teilfrage sowie das Plugin, mit dem die
Teilfrage beantwortet wird. Maxima-Variablen werden dabei bis zu ihren Quellen verfolgt. Eine Teilfrage ohne solche
Bezüge bekommt keinen Button.

### Position des Buttons: Tag [INP] {#position-des-buttons-tag-inp}

Ohne weitere Angabe steht der Button am Anfang der Teilfrage. Mit dem Tag `[INP]` im Fragetext lässt er sich an eine
beliebige Stelle setzen:

| Tag | Wirkung |
|-----|---------|
| `[INP]` | Button der **nächsten** Teilfrage (des nächsten Platzhalters `[Qx]` nach dem Tag) an diese Stelle |
| `[INP Q2]` | Button der Teilfrage `Q2` an diese Stelle – an beliebiger Stelle im Fragetext |

Beispiel B mit dem Button unter dem Bodediagramm statt am Anfang von c):

```html
<li>Das Bodediagramm deiner Übertragungsfunktion (mit deinen Werten aus a und b):<br />
[PIG Plugin1] [INP]<br />
Wie groß ist der Betrag bei $\omega = 10 \cdot \omega_g$ in dB? $|G| = $ [Q2] dB</li>
```

<img src="button-inp.png" style="width:700px">

* Groß-/Kleinschreibung ist egal (`[inp]`).
* Hängt die Teilfrage nicht von Eingaben ab (kein Button), bleibt an der Stelle des Tags nichts stehen. Ein `[INP]`
  ohne Teilfragenname hinter der letzten Teilfrage wird entfernt.

### Bauteile eines Plugins mit Eingaben berechnen {#bauteile-eines-plugins-mit-eingaben-berechnen}

Plugins wie [Wsr](../../Plugins/Wsr/index.md) legen für ihre Bauteile (zB. `R1`, `C1`) beim Übernehmen im
[Plugin-Dialog](../../Plugins/DefinitionvonPlugins/index.md) automatisch Datensätze an. Sollen diese Werte aus
Schülereingaben berechnet werden (zB. in Maxima `R1: Q0`), dürfen die Datensätze nicht existieren: Datensätze werden
vor Maxima eingesetzt, die Berechnung wäre dann schon mit den Zufallswerten fertig.

Dazu im Plugin-Dialog der LeTTo-App beim Plugin das Häkchen **„Datensätze“** ausschalten und die Datensätze der
Bauteile löschen. Die Einstellung wird mit der Frage gespeichert, die Datensätze werden danach nicht mehr neu angelegt.

### Datensatznamen Q0 bis Q100

Die Namen `Q0` bis `Q100` sind für Teilfragen reserviert. In der Bibliothek lassen sich Datensätze mit diesen Namen
nicht mehr anlegen (kleingeschrieben, zB. `q1`, ist erlaubt). Bei älteren Fragen mit solchen Datensätzen hat in der
Angabe der Teilfragenname Vorrang; die Beurteilung setzt dort wie bisher keine Schülerergebnisse ein.

### Beurteilung

Die Beurteilung verwendet dieselben Werte wie die Angabe: Kommt im Lösungsausdruck einer Teilfrage der Name einer
anderen Teilfrage vor, wird mit der Eingabe gerechnet ([Folgefehlerbehandlung](../Folgefehlerbehandlung/index.md)).
Das gilt auch über Maxima-Variablen: Beim Durchrechnen ist `Q0` noch unbekannt, Maxima lässt es symbolisch stehen
(aus `I2: U2/Q0` und `P2: U2*I2` wird zB. die Lösung `49 V²/Q0`), bei der Beurteilung wird die Eingabe eingesetzt.

* Fragen ohne Vorberechnung müssen dafür im Editor gespeichert und durchgerechnet sein.
* **Grenze:** Maxima-Berechnungen, die nicht symbolisch bleiben können – Bedingungen wie `if Q0>5 then …`,
  numerische Verfahren wie `find_root` oder Listenoperationen auf Plugin-Eingaben –, werden bei der Beurteilung nicht
  mit der Eingabe neu gerechnet. Die Angabe zeigt in diesen Fällen (bei Vorberechnung) trotzdem die richtigen Werte.
* Fehlt die Eingabe der Quell-Teilfrage, kann die abhängige Teilfrage nicht berechnet werden und wird als falsch beurteilt.

## Beispiele

### Beispiel A: Weiterrechnen mit dem eingegebenen Widerstand

Datensätze `U`, `I`, `U2` (in V bzw. A). Maxima:

```
R:U/I
I2:U2/Q0
P2:U2*I2
```

Angabetext (gekürzt):

```
a) Berechne den Widerstand: $R = $ [Q0]
b) Derselbe Widerstand wird an die Spannung $U_2 = {U2}$ gelegt. Mit deinem Widerstand aus a)
   fließt dann der Strom $I_2 = {=I2}$. Berechne die Leistung: $P_2 = $ [Q1]
```

Lösungen: Q0 `R` (Einheit Ohm), Q1 `P2` (Einheit W). Nach Eingabe von zB. `100 Ohm` in a) und Klick auf den Button
zeigt b) den Strom mit 100 Ω. Wer mit dem eigenen (falschen) Widerstand richtig weiterrechnet, bekommt b) richtig.

### Beispiel B: Bodediagramm aus den eigenen Eingaben

a) fragt die Grenzkreisfrequenz ω<sub>g</sub>, b) die Verstärkung K ab, c) zeigt das Bodediagramm von
G(s) = K/(1+s/ω<sub>g</sub>) mit den eigenen Werten. Maxima:

```
wg:1/(R*C)
K:R2/R1
Gs:Q1/(1+s/Q0)
wmin:Q0/100
wmax:Q0*100
Gdb:20*log10(Q1)-10*log10(101)
```

Plugin-Definition: `[PI Plugin1 Plot "G(s):=Gs;bode;s:wmin,wmax;abs:-40,40"]`, im Angabetext von c) der Tag
`[PIG Plugin1]`. Lösung von c) (Betrag bei 10·ω<sub>g</sub> in dB): `Gdb`. Die Bilder oben zeigen dieses Beispiel.

### Beispiel C: Gezeichnete Kurve in einem zweiten Diagramm

In Teilfrage e) zeichnen die Schülerinnen und Schüler mit dem Plot-Plugin (`input=polyline`) den Verlauf y(t). In f)
wird diese Kurve in einem zweiten Plot-Plugin angezeigt, dort werden weitere Zeitpunkte markiert (`input=vline`):

```
Maxima:   yyvec:Q6
Plugin2:  e(t,y):=Evec; ... yy(t,y):=yyvec; yy:color=red; input=vline
```

<img src="ticket-q7.png" style="width:600px">

## Hinweise

* Die Funktion ist nur in der LeTTo-App verfügbar, nicht in der alten Testansicht und (noch) nicht in LeTTo-Private.
* In der Ergebnisansicht nach der Abgabe wird kein Button angezeigt.
* Datensätze in einer `.lto`-Datei werden in SI-Grundeinheiten angegeben (zB. `0.000000047` für 47 nF).
