# Logische Ausdrücke

[Zurück zu Berechnungen](../../../index.md) · [Weitere Funktionen dieser Gruppe](../index.md)

Diese Seite beschreibt, wie logische (boolesche) Ausdrücke im internen Parser geschrieben werden, welche Schreibweisen
Schüler bei der Zieleinheit [symbolboolsch](../../../ZielEinheit/index.md) verwenden dürfen und wie die Lösung angezeigt wird.

## Operatoren des Parsers und Bindungsstärke

Die Operatoren rechnen bei Ganzzahlen bitweise und bei booleschen Werten (`true`, `false`) logisch.
Je höher die Priorität, desto stärker bindet der Operator.

| Priorität | Operator | Bedeutung | Funktion | Assoziativität |
|---|---|---|---|---|
| 120 | `!a` | NICHT (Präfix) | `not(a)`, `lnot(a)` | – |
| 22 | `a & b`, `a and b`, `a nand b` | UND, NAND | `band`, `land`, `bnand` | links |
| 21 | `a xor b`, `a xnor b` | EXKLUSIV-ODER, XNOR | `bxor`, `bxnor` | links |
| 20 | <code>a &#124; b</code>, `a or b`, `a nor b` | ODER, NOR | `bor`, `lor`, `bnor` | links |
| 18 | `a imp b` | Implikation (a → b) | `bimp` | **rechts**: `a imp b imp c` = `a imp (b imp c)` |
| 16 | `a equiv b` | Äquivalenz (a ↔ b) | `bequiv` | links |

Damit gilt wie in der Schule „UND vor ODER“: `a|b&c` = `a|(b&c)`, `a xor b&c` = `a xor (b&c)`, `a|b xor c` = `a|(b xor c)`.
Vergleiche wie `a<b` binden stärker als alle logischen Operatoren.

**Geändert im Dezember 2026:** Bis dahin hatten `|`/`or` 20, `&`/`and` 21, `xor` 22 und `imp` 23, d. h. `xor` und `imp`
banden stärker als UND. Eine Prüfung aller Fragen der Schul-Datenbanken ergab keine Frage, die `xor` oder `imp` mit `&` oder `|`
ohne Klammern mischt; bestehende Fragen sind daher nicht betroffen.

### NICHT bei Ganzzahlen

`!` ist bei Ganzzahlen weiterhin die **bitweise** Negation mit BigInteger ohne feste Bitbreite: `!1` ergibt `-2`
(Zweierkomplement `~x = -x-1`), nicht `0`. Das bleibt bewusst so, weil bestehende Fragen zur Bitarithmetik darauf beruhen und weil
eine Ganzzahl ohne Bitbreite keine eindeutige „logische“ Negation hat. Für logische Ausdrücke `true`/`false` verwenden; bei
`symbolboolsch` werden `0` und `1` der Schülereingabe automatisch zu `false` und `true`.

## Schreibweisen der Schülereingabe (symbolboolsch)

Bei der Zieleinheit `symbolboolsch` wird die Schülereingabe (Text oder MathQuill/TeX) vor der Auswertung in die Parser-Syntax
übersetzt. Groß- und Kleinschreibung der Wortoperatoren ist egal; Variablen werden unverändert übernommen.

| Bedeutung | erlaubte Schreibweisen |
|---|---|
| UND | `A·B` `A⋅B` `A∙B` `A*B` `A&B` `A&&B` `A∧B` `A AND B` `A UND B` `and(A,B,…)` `band(…)` `land(…)` `\cdot` `\land` `\wedge` `\times` `\&` |
| ODER | `A+B` <code>A&#124;B</code> <code>A&#124;&#124;B</code> `A∨B` `A OR B` `A ODER B` `or(A,B,…)` `bor(…)` `lor(…)` `\lor` `\vee` |
| NICHT | `!A` `/A` `¬A` `~A` `A'` (auch `(A+B)'`) `A̅` (Überstrich) `NOT A` `NICHT A` `not(A)` `lnot(A)` `\overline{…}` `\bar{…}` `\neg` `\lnot` |
| EXKLUSIV-ODER | `A⊕B` `A⊻B` `A^B` `A XOR B` `xor(A,B,…)` `bxor(…)` `\oplus` `\veebar` |
| NAND | `A↑B` `A⊼B` `A NAND B` `nand(A,B,…)` `bnand(…)` `\uparrow` `\barwedge` |
| NOR | `A↓B` `A⊽B` `A NOR B` `nor(A,B,…)` `bnor(…)` `\downarrow` |
| XNOR | `A⊙B` `A XNOR B` `xnor(A,B,…)` `bxnor(…)` `\odot` |
| Implikation | `A→B` `A⇒B` `A->B` `A=>B` `A IMP B` `bimp(A,B)` `\rightarrow` `\Rightarrow` `\to` `\implies` |
| Äquivalenz | `A↔B` `A⇔B` `A<->B` `A<=>B` `A≡B` `A==B` `A EQUIV B` `bequiv(A,B)` `\leftrightarrow` `\Leftrightarrow` `\iff` `\equiv` |
| Konstanten | `1` `0` `true` `false` `wahr` `falsch` `high` `low` |
| Klammern | `( )` `[ ]` `{ }` sowie `\left( … \right)` |

Funktionen mit mehr als zwei Parametern (`nand(A,B,C)`) bedeuten die Negation der Verknüpfung aller Parameter (`!(A&B&C)`).

**Nebeneinanderschreiben** (`AB` = `A·B`, `AB'+A'B`, `(A+B)(C+D)`) ist nur mit dem Zieleinheit-Parameter `implicitand` erlaubt und
nur, wenn alle Variablen der Lösung aus einem Zeichen bestehen. Ohne den Parameter ist `AB` eine eigene Variable.

`H` und `L` werden im Plugin Logic als Konstanten gelesen, wenn sie keine Eingänge sind. Im normalen Antwortfeld sind `H` und `L`
Variablen.

Ein Syntaxfehler wird dem Schüler als Meldung angezeigt, zum Beispiel:

| Eingabe | Meldung (gekürzt) |
|---|---|
| `A+` | Der Ausdruck ist unvollständig … |
| `(A+B` | Die Klammer '(' an Stelle 1 wird nicht geschlossen. |
| `A/B` | … / bedeutet NICHT … |
| `2A` | … erlaubt sind nur 0 und 1 … |
| `A B` | Zwischen 'A' und 'B' fehlt ein Operator … |

Die Lösung und die Schülereingabe werden über die vollständige Wahrheitstabelle verglichen (höchstens 16 Variablen). Eine
Lösung des Lehrers mit `*` und `+` (z. B. `a*b+c`) wird ebenfalls als logischer Ausdruck verglichen.

## Anzeige der Lösung

Die Schreibweise der Lösung und der Vorschau wird mit dem Zieleinheit-Parameter `logic(stil,konstanten)` gewählt:

| Stil | Beispiel <code>!A&amp;B&#124;!(C xor D)</code> | NAND / NOR / XNOR |
|---|---|---|
| `schule` (Standard) | A̅·B + (C ⊕ D) mit Überstrich | Überstrich über UND/ODER/XOR |
| `logik` | ¬A ∧ B ∨ ¬(C ⊕ D) | ↑ ↓ ⊙ |
| `c` | !A&B &#124; !(C^D) | !(…) |
| `text` | NOT A AND B OR NOT (C XOR D) | NAND NOR XNOR |

Konstanten: `01` (Standard), `tf` (true/false), `hl` (H/L). Beispiel: `symbolboolsch;logic(logik,hl)`.

## Funktionen für Normalformen

| Funktion | Ergebnis |
|---|---|
| [dnf](../dnf/index.md)(ausdruck) | vollständige disjunktive Normalform |
| [knf](../knf/index.md)(ausdruck) | vollständige konjunktive Normalform |
| [lmin](../lmin/index.md)(ausdruck) | minimale disjunktive Form (KV-Diagramm, Quine-McCluskey) |
| [lminknf](../lminknf/index.md)(ausdruck) | minimale konjunktive Form |

## Programmrevision

**Verfügbar seit:** Aufgabe plugin-logic (Dezember 2026).

## Datum der letzten Änderung

**Diese Dokumentationsseite:** 22.12.2026.

## Grundlage

Java-Implementierung `at.letto.math.logic.LogicNotation`, `LogicExpr`, `LogicFunctions` und `Calculate.java` (letto-math).

[Zurück zu Berechnungen](../../../index.md)
