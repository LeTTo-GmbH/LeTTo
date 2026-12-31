# Elektronik
Das Plugin **Elektronik1** zeichnet und berechnet Schaltungen mit Operationsverstärker, Bipolartransistor und
Feldeffekttransistor. Die Formeln für das Maxima-Feld entstehen wie bei [Wsr](../../Plugins/Wsr/index.md) und
[Gsr](../../Plugins/Gsr/index.md) automatisch aus der Schaltung.

Stil, Layout und Bilder im Browser: siehe [Schaltungen im Browser](../../Plugins/Schaltungen-Browser/index.md).

![Emitterschaltung](emitterschaltung.png)

## Schnellstart
1. Plugin `Elektronik1` hinzufügen und im Konfigurationsdialog unter **Grundschaltung** eine Schaltung **einsetzen**
   oder als weitere **Stufe** anhängen.
2. Beim Übernehmen legt LeTTo für jedes R, L und C sowie für die Transistorwerte einen Datensatz an, wenn es noch
   keinen gibt. Vorhandene Datensätze bleiben unverändert.
3. Ins Maxima-Feld `[PIM Elektronik1/]` schreiben.
4. **Vorberechnung** und **Parser** einschalten (siehe [Rechenmodus](#rechenmodus)).
5. In der Teilfrage die gesuchte Größe eintragen, z. B. `Vu` oder `dcICT1`.

## Schreibweise
`Schaltung,Schaltung,…;Optionen` – mehrere Schaltungen sind hintereinander geschaltete Stufen.

* Jeder Platz darf eine beliebige Beschaltung aus R, L und C sein: `+` für Serie, `*` für parallel, z. B. `RE1+RE2*CE`.
* Einen Platz auslassen: `LL` (offen) oder `KS` (Kurzschluss). Am Ende dürfen Plätze entfallen.
* Bauteil mit Wert: `KOMPNI(R1'2k2',R2'5k')`. Gleichwertig sind `R1'2k2'`, `R1'2.2k'`, `R1'2.2kOhm'` und `R1'2200'`, ebenso
  `C1'100n'` oder `L1'10mH'`. Eine angegebene Einheit muss zum Bauteil passen, `R1'2.2uF'` ist ein Fehler.
* In der Schaltung stehen Werte ohne Einheit, wie in der Elektronik üblich: `2k2` oder `2.2k`, je nach Eingabe.
* Wert statt Name: `KOMPNI(1kOhm,5kOhm)`, auch `2k2Ohm`, `100nF` oder `10mH`. Die Bauteile werden durchnummeriert (hier R1 und R2,
  bereits verwendete Namen werden übersprungen), der Wert steht in der Schaltung, ein Datensatz ist nicht nötig.
* Umbenennen in der Zeichnung: `TE(RB1,RB2,R1,RE);R1:RC`. Der Datensatz heißt weiter `R1`.
  `RC`, `RL` und `RS` sind als Name nicht möglich, weil sie als Bauteilfolge gelesen werden.
* Schaltungen mit mehreren Eingängen sind nur als erste Stufe möglich.

## Schaltungen
Knoten: e Eingang, a Ausgang, n/p invertierender/nichtinvertierender Eingang, M Masse, x und y innere Knoten.

### Operationsverstärker

| Aufruf | Schaltung | Beschaltung | besondere Ergebnisse |
|---|---|---|---|
| `OPVI(Z1,Z2)` | invertierend | Z1 e–n, Z2 n–a | |
| `OPVI(R1,C1)`, `OPVI(C1,R1)` | Integrierer, Differenzierer | | |
| `OPVNI(Z1,Z2)` | nichtinvertierend | Z1 n–M, Z2 n–a | |
| `OPVU()` | Spannungsfolger | | |
| `OPVSUB(Z1,Z2,Z3,Z4)` | Subtrahierer | Z1 e1–n, Z2 n–a, Z3 e2–p, Z4 p–M | |
| `OPVADD(Z1,…,ZF)` | Addierer | Z1… von e1… nach n, der letzte Platz ist die Rückkopplung | |
| `OPVINST(Z1,…,Z7)` | Instrumentenverstärker | Z1 n1–n2, Z2 n1–a1, Z3 n2–a2, Z4 a1–n3, Z5 n3–a, Z6 a2–p3, Z7 p3–M | |
| `OPVT(Z1,Z2,Z3,Z4)` | invertierend mit T-Glied in der Rückkopplung | Z1 e–n, Z2 n–x, Z3 x–a, Z4 x–M | |
| `OPVT(Z1,Z2,Z3,Z4,Z5)` | überbrücktes T-Glied | wie oben, dazu Z5 n–a | |
| `OPVLOG(R1)`, `OPVEXP(R1)` | Logarithmierer, Exponentierer | Diode D1 ist eingebaut | |
| `OPVMFB(Z1,…,Z5)` | Filter 2. Ordnung, Gegenkopplung | Z1 e–x, Z2 x–M, Z3 x–a, Z4 x–n, Z5 n–a | `V0`, `omega0`, `f0`, `Qp`, `D` |
| `OPVSK(Z1,…,Z6)` | Filter 2. Ordnung, Mitkopplung | Z1 e–x, Z2 x–p, Z3 x–a, Z4 p–M, Z5 n–M, Z6 n–a; ohne Z5, Z6 ist V = 1 | `V0`, `omega0`, `f0`, `Qp`, `D` |

Beim idealen Operationsverstärker wirkt das T-Glied von `OPVT` wie ein Rückkopplungswiderstand `R2 + R3 + R2·R3/R4`. Mit
R2 = R3 = 100 kΩ und R4 = 1 kΩ sind das 10,2 MΩ.

### Komparatoren und Oszillatoren

| Aufruf | Schaltung | Beschaltung | besondere Ergebnisse |
|---|---|---|---|
| `KOMP()` | Komparator | Ue an p, Uref an n | `UaAuf`, `UaAb` |
| `KOMPI(Z1,Z2)` | Schmitt-Trigger, invertierend | Ue an n, Z1 Uref–p, Z2 p–a | `UeH`, `UeL`, `UHyst`, `UM` |
| `KOMPNI(Z1,Z2)` | Schmitt-Trigger, nichtinvertierend | Uref an n, Z1 e–p, Z2 p–a | `UeH`, `UeL`, `UHyst`, `UM` |
| `OPVAST(R1,R2,R3,C1)` | Rechteckgenerator | R1 p–M, R2 p–a, R3 a–n, C1 n–M | `UeH`, `UeL`, `tau`, `tH`, `tL`, `f0` |
| `OPVWIEN(R1+C1,R2*C2,R3,R4)` | Wien-Brücken-Oszillator | Z1 a–p, Z2 p–M, Z3 n–M, Z4 n–a | `omega0`, `f0`, `Vmin`, `V` |
| `OPVPHASE(C1,R1,C2,R2,C3+R3,R4)` | Phasenschieber-Oszillator | drei RC-Glieder, R4 Rückkopplung | `omega0`, `f0`, `RFmin` |

Der Ausgang eines Komparators und des Rechteckgenerators `OPVAST` erreicht `UaP = Upos − dUpos` und `UaN = Uneg + dUneg`.

* `dUpos`, `dUneg`: Abstand zur positiven und zur negativen Versorgungsspannung, beide als positive Werte. LeTTo legt die
  Datensätze mit 0 V an. Mit `dUpos` = 1,5 V und `Upos` = 15 V liegt der Ausgang auf 13,5 V.
* `UaP`, `UaN`: Gibt es Datensätze mit diesen Namen, gelten sie direkt und `dUpos` bzw. `dUneg` wirkt nicht.

### Transistor und FET

| Aufruf | Schaltung |
|---|---|
| `TE(RB1,RB2,R1,ZE,CK1,CK2,Z)` | Emitterschaltung: R1 am Kollektor, ZE am Emitter, Z Last |
| `TC(RB1,RB2,ZE,CK1,CK2,Z)` | Kollektorschaltung |
| `TB(RB1,RB2,R1,ZE,CB,CK1,CK2,Z)` | Basisschaltung: CB von der Basis nach Masse, Eingang am Emitter |
| `FS(RG1,RG2,RD,Z,CK1,CK2,Z)` | Sourceschaltung |
| `FD(RG1,RG2,Z,CK1,CK2,Z)` | Drainschaltung |
| `FG(RG1,RG2,RD,Z,CG,CK1,CK2,Z)` | Gateschaltung |
| `TDIFF(R1,R2,RE)` | Differenzverstärker mit Emitterwiderstand, Ausgänge `Ua1` und `Ua2` |
| `TDIFFI(R1,R2)` | Differenzverstärker mit Stromquelle (`Iq`, `rq`) |
| `TSP(R1,R2)` | Stromspiegel: R1 Referenzzweig, R2 Last |
| `TSQ(RB1,RB2,RE,R1)` | Stromquelle mit Spannungsteiler, R1 Last |
| `TSQZ(R1,RE,R2)` | Stromquelle mit Z-Diode, R1 Vorwiderstand, R2 Last |
| `OPVSQ(R1,R2)` | Stromquelle mit OPV, R1 Messwiderstand, R2 Last |

Transistorgrößen tragen den Namen des Transistors (`T1`, `T2` …):

| Name | Bedeutung |
|---|---|
| `dcIBT1`, `dcICT1`, `dcIET1`, `dcUCET1` | Arbeitspunkt des Bipolartransistors |
| `dcIDT1`, `dcUGST1`, `dcUDST1` | Arbeitspunkt des FET |
| `ST1`, `rBET1` | Steilheit und Eingangswiderstand |
| `Vu`, `Vi`, `re`, `ra` | Verstärkungen und Widerstände im Durchlassbereich |
| `Vd`, `Vgl`, `CMRR` | Gegentakt-, Gleichtaktverstärkung und ihr Verhältnis |
| `absUa`, `argUa` | Betrag und Winkel der Ausgangsspannung bei der Frequenz `f` |

Modell: Die Basis-Emitter-Spannung `dcUBET1` ist konstant, `BT1` ist die Gleichstrom-, `betaT1` die
Wechselstromverstärkung. Der MOSFET rechnet mit `ID=K*(UGS-Uth)^2`, der Sperrschicht-FET mit `IDSS` und `UP`.

## Optionen

| Angabe | Wirkung |
|---|---|
| `;pnp` | pnp-Transistor (Standard `npn`), die Versorgung ist negativ |
| `;pmos`, `;njfet`, `;pjfet` | FET-Typ (Standard `nmos`) |
| `;real` | realer OPV (`A0`, `fT`) bzw. Transistor mit Ausgangswiderstand und Kapazitäten; legt die Datensätze dafür an |
| `;h` | zusätzlich h-Parameter `h11eT1`, `h21eT1` |

## Bilder

| PIG-Tag | Bild |
|---|---|
| `[PIG Elektronik1 "S w50"]` | Schaltung |
| `[PIG Elektronik1 "bode Ua,F"]` | Bodediagramm über der Frequenz, ideal |
| `[PIG Elektronik1 "bode Ua,F,real"]` | Bodediagramm mit realem OPV bzw. Transistor |
| `[PIG Elektronik1 "bode Ua,F,ideal,real"]` | beide Kurven in einem Diagramm, `Gr` ist die reale |
| `[PIG Elektronik1 "hyst w50"]` | Kennlinie Ua(Ue) eines Komparators mit Hysterese |

![Bodediagramm einer Emitterschaltung, ideal und real](bode-ideal-real.png)

![Hysterese eines invertierenden Schmitt-Triggers](hysterese.png)

## Rechenmodus
Empfohlen sind **Vorberechnung** und **Parser** gemeinsam. Alle Schaltungen funktionieren damit, die Einheiten stimmen.

* **Nur Vorberechnung (Maxima):** funktioniert ebenfalls. Bei großen Schaltungen fehlen Real- und Imaginärteil der
  Größen einzelner Bauteile oder deren Betrag und Winkel; Ausgangsspannung und Eingangsstrom sind immer vollständig.
* **Ohne Vorberechnung (symbolisch):** für OPV-Schaltungen geeignet. Bei Transistoren gibt es für Wechselspannung nur
  Ausgangsspannung, Eingangsstrom und die Kennwerte. Die lesbaren Formeln mit `rBET1` und `ST1` heißen `symVu`, `symre`,
  `symra` und `symG`. Der reale Transistor (`;real`) ist symbolisch zu umfangreich.

Fehlt ein Datensatz, bleibt das Ergebnis symbolisch oder heißt `unbekannt`.

## Grenzen
* Berechnet wird das Kleinsignalverhalten um den Arbeitspunkt. Der Arbeitspunkt wird nicht auf Übersteuerung geprüft.
* Instabile Schaltungen werden gemeldet, das Gleichungssystem allein würde ein scheinbar gültiges Ergebnis liefern.
* Beliebige Schaltungen außerhalb der Grundschaltungen und ihrer Verkettung sind nicht möglich.
