# Logic – logische Schaltungen
Das Plugin **Logic** zeichnet Schaltnetze und Schaltwerke aus logischen Ausdrücken oder einer Netzliste und zeigt dazu
Wahrheitstabelle, KV-Diagramm, Ausdruck, Zeitdiagramm, Zustandsdiagramm und eine Darstellung wie ein Logikanalysator.
Schüler können KV-Diagramme, Schleifen, Wahrheitstabellen, Ausdrücke, Schaltungen und Zeitverläufe eingeben.
Die Schaltzeichen folgen DIN EN 60617-12, mit `stil=ansi` der amerikanischen Norm. Gezeichnet wird im Browser,
das Bild für Druck und PDF zeichnet derselbe Programmcode am Server. Logic ersetzt [DigiGraph](../DigiGraph/index.md)
für neue Beispiele; bestehende DigiGraph-Beispiele bleiben unverändert.

siehe auch: [Plugins](../index.md), [logische Ausdrücke im Parser](../../Berechnungen/func/boolesche-boolsche-funktionen/logische-ausdruecke/index.md)

| Schaltbild (DIN) | Schaltbild (ANSI) |
|---|---|
| ![DIN](schaltbild-din.svg) | ![ANSI](schaltbild-ansi.svg) |

## Signale definieren
Jede Zeile (oder durch `;` getrennt) definiert ein Signal, eine Einstellung oder einen Layout-Befehl.
Kommentare beginnen mit `//`. Variablen der Frage werden mit `{name}` eingesetzt (z. B. `Y(A,B,C) = tt({m})`).

| Zeile | Bedeutung |
|---|---|
| `Y = A & !B \| C` | Ausgang als Ausdruck |
| `Y(A,B,C) = minterms(1,3,5, dc=7)` | Funktion über Minterme (A = höchstwertiges Bit), Don't-Care mit `dc=` |
| `Y(A,B,C) = maxterms(0,2)` | Funktion über Maxterme |
| `Y(A,B,C) = tt(0x6A)` oder `tt("01101010")` | Wahrheitstabelle als Zahl (Bit i = Zeile i) bzw. als Spalte |
| `[S,Co] = fa(A,B,Ci)` | Baustein mit mehreren Ausgängen |
| `G1: Y = A & B` | Name des Gatters für Layout-Befehle |
| `def HA(a,b) -> s,c` … `end` | eigener Baustein (Teilschaltung), Aufruf wie ein Baustein; im Schaltbild ein Kasten mit Namen und Anschlüssen |
| `seg7(D,C,B,A)`, `led(A & B)` | Anzeigen ohne Ausgang (keine Zuweisung nötig) |

**Achtung:** Signale nicht wie Teilfragen benennen (`Q0`, `Q1`, …), wenn die Frage Teilfragen hat. LeTTo hält solche
Namen in der Plugin-Definition für Schülereingaben und zeichnet das Bild dann erst nach der Eingabe. Besser `QA`, `QB`
oder `Q` verwenden.

### Schreibweisen
In der Konfiguration und bei Schülereingaben sind alle gängigen Schreibweisen erlaubt:

| Verknüpfung | Schreibweisen |
|---|---|
| UND | `&` `&&` `*` `·` `∧` `and` `und`; mit `implicit=on` auch `AB` (nur bei Eingängen mit einem Buchstaben) |
| ODER | `\|` `\|\|` `+` `∨` `or` `oder` |
| NICHT | `!A` `/A` `~A` `¬A` `A'` `not A` |
| weitere | `xor` `^` `⊕`, `nand` `↑`, `nor` `↓`, `xnor`, `imp` `->`, `equiv` `<->` |
| Konstanten | `0` `1` `true` `false` |

Bindung: NICHT vor UND/NAND vor XOR/XNOR vor ODER/NOR vor imp vor equiv.

### Bausteine

| Baustein | Aufruf |
|---|---|
| Multiplexer, Demultiplexer | `Y = mux(S, D0, D1)`, `Y = mux([S1,S0],[D0,D1,D2,D3])`, `[Y0,Y1] = demux(S, D)` |
| Decoder, Encoder | `[Y0,Y1,Y2,Y3] = dec([A1,A0], en=E)`, `[A1,A0,V] = enc([I3,I2,I1,I0])` |
| Addierer, Komparator | `[S,C] = ha(A,B)`, `[S,Co] = fa(A,B,Ci)`, `add(...)`, `[GT,EQ,LT] = cmp(...)` |
| Flipflops | `[Q,Qn] = dff(D, C, set=S, reset=R, edge=neg)`, `jkff(J,K,C)`, `tff(T,C)`, `rsff(S,R)`, `dlatch(D,E)` |
| Zähler, Schieberegister | `Q[3:0] = counter(C, mod=10, dir=down)`, `Q[3:0] = shift(D, C)` |
| Anzeigen | `H = seg7([D3,D2,D1,D0])`, `L = led(Y)` |

![Volladdierer und Flipflop](volladdierer.svg)

### Quellen für Zeitdiagramme und Analysator
`C = clock(1us)`, `D = bits("0110", 1us)`, `P = pulse(2us, 1us)`, `L = levels(0:0, 2us:1)`, `Q = counter(4, 1us)`,
`U = uart("Hi", 9600)`, `S = spi(0xA5, 1MHz)` (Signale `S.SCK`, `S.MOSI`, `/S.CS`), `I = i2c(0x50:w:0x12)`,
`X = can(0x123:0x11,0x22, 500k)`. Die DigiGraph-Schreibweisen (`bit:`, `uart:`, `spi:`, `i2c:`) werden ebenfalls erkannt.

## Einstellungen

| Einstellung | Werte |
|---|---|
| `show=` | schaltung, tabelle, kv, ausdruck, zeit, zustand, zustandstabelle, analysator, editor |
| `stil=` | din (Standard), ansi |
| `notation=` | schule (Überstrich, ·, +), logik (∧ ∨ ¬), c, text; `konst=01\|tf\|hl` |
| `negation=` | kreis (Negation am Gattereingang) oder gatter (eigenes NICHT-Gatter) |
| `leitungen=` | on: Eingänge als senkrechte Leitungen, off: als Anschlüsse |
| `form=` | min, dnf, knf, minknf (Ausdruck und Schleifen), bei Eingaben auch nand, nor (eine einzelne Negation `!C` zählt als NAND bzw. NOR mit verbundenen Eingängen) |
| `kvlabel=` | balken (Standard) oder gray; `schleifen=on` zeichnet minimale Schleifen |
| `inputs=`, `outputs=` | Reihenfolge der Ein- und Ausgänge |
| `zeit=`, `raster=`, `signale=` | Zeitbereich (`0..10us`), Raster, gezeigte Signale (Busse `Q[3:0]`) |
| `delay=`, `start=` | Gatterlaufzeit, Anfangszustand (`Q:1`) |
| `kanaele=`, `trigger=`, `cursor=`, `view=` | Logikanalysator (bis 16 Kanäle) |
| `sim=on` | Simulation im Browser durch Anklicken der Eingänge |

Layout: `move(G1,20,0)`, `pos(G1,100,40)`, `label(G1,"Text")`, `fix(G1)` (Vorgabe im Editor).

| KV-Diagramm | Wahrheitstabelle | Ausdruck |
|---|---|---|
| ![KV](kv-schleifen.svg) | ![Tabelle](tabelle.svg) | ![Ausdruck](ausdruck.svg) |

| Zeitdiagramm | Zustandsdiagramm |
|---|---|
| ![Zeit](zeitdiagramm.svg) | ![Zustand](zustand.svg) |

![Logikanalysator](analysator.svg)

## Bilder im Fragetext
`[PIG Logic1 ""]`, `[PIG Logic1 "w50"]` (50 % Breite), `[PIG Logic1 "show=kv;schleifen=on"]`.
Einstellungen im PIG gelten nur für dieses Bild.

## Schülereingaben

| Einstellung | Eingabe |
|---|---|
| `input=kv(Y)` | KV-Diagramm ausfüllen (Zellen anklicken: leer → 1 → 0 → x) |
| `input=schleifen(Y)` | Schleifen im KV-Diagramm einzeichnen (`minimal=off`: jede gültige Überdeckung) |
| `input=tabelle(Y)` | Ausgangsspalte der Wahrheitstabelle ausfüllen |
| `input=ausdruck(Y)` | Ausdruck eingeben (`minimal=on`, `form=dnf\|knf\|nand\|nor`) |
| `input=editor` | Schaltung zeichnen; `aufwand=gatter<=3`, `nur=nand,not`, `bausteine=and,or,not`; feste Teile mit `fix()` |
| `input=zeit(Q)` | Zeitverlauf skizzieren (Raster mit `raster=`) |

`score=streng` vergibt nur volle oder keine Punkte, sonst gibt es Teilpunkte. Bewertet wird am Server; die Lösung wird
nicht an den Browser geschickt.

## Rechenfunktion
In Formeln der Frage (Lösungsfeld, Maxima-Feld mit LeTTo-Parser, `{=...}` im Text) ruft `plugin("Logic1","Y")` die
Rechenfunktion des Plugins `Logic1` für den Ausgang Y auf (Ausdruck wie in der Schaltung). Der dritte Parameter wählt
das Ergebnis:

| Aufruf | Ergebnis |
|---|---|
| `plugin("Logic1","Y","min")` | minimale DNF |
| `"dnf"`, `"knf"`, `"minknf"` | kanonische DNF, kanonische KNF, minimale KNF |
| `"tt"` | Zahl der Wahrheitstabelle (Bit i = Zeile i) |
| `"anzahl"` | Anzahl der Einsen |
| `"minterms"`, `"maxterms"` | Liste als Text, z. B. 1,3,5 |
| `"tex"`, `"text"` | Ausdruck als LaTeX bzw. Text, kombinierbar mit der Form: `"min,tex"` |

Die Frage muss mit dem LeTTo-Parser rechnen (nicht mit Maxima).

## Grafischer Editor
Im Konfigurationsdialog öffnet **Grafischer Editor** die Schaltung zum Bearbeiten: Bausteine aus der Palette einfügen,
verschieben, Ausgang und Eingang nacheinander anklicken verbindet sie, ein Eingang allein trennt ihn. Mit
**Übernehmen** wird die Schaltung als Netzliste mit `pos(...)` in die Konfiguration geschrieben. Derselbe Editor dient
mit `input=editor` als Schülereingabe.
