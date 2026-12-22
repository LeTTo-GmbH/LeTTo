# boolesche(boolsche) Funktionen

[Zurück zu Berechnungen](../../index.md) · [Alle Funktionen](../index.md)

Schreibweisen, Bindungsstärken und Ausgabe logischer Ausdrücke: [Logische Ausdrücke](logische-ausdruecke/index.md)

| Funktion | Beschreibung |
| --- | --- |
| [between](between/index.md) | prüft ob Parameter1 kleiner als Parameter2 und Parameter2 kleiner als Parameter 3 . Parameter 4 und 5 können optinal für die Toleranz verwendet werden. DEMO-Beispiel |
| [eq](eq/index.md) | gleich eq(wert1,wert2),eq(wert1,wert2,toleranz),eq(wert1,wert2,toleranz,absolut) DEMO-Beispiel |
| [eqruntime](eqruntime/index.md) | symbolischer Vergleich, welcher **symbolisch erst bei der Ergebnisberechnung** ausgeführt wird. Muss verwendet werden, wenn bei Vergleichen symbolische Antworten von Schülern (Q0,Q1,...) verwendet werden. DEMO-Beispiel |
| [ge](ge/index.md) | größer gleich ge(wert1,wert2),ge(wert1,wert2,toleranz),ge(wert1,wert2,toleranz,absolut) DEMO-Beispiel |
| [gt](gt/index.md) | größer DEMO-Beispiel |
| [land](land/index.md) | logisches UND DEMO-Beispiel |
| [le](le/index.md) | kleiner gleich le(wert1,wert2),le(wert1,wert2,toleranz),le(wert1,wert2,toleranz,absolut) DEMO-Beispiel |
| [lnot](lnot/index.md) | logisches NICHT, wie not jedoch wird es von Maxima nicht ausgewertet DEMO-Beispiel |
| [lor](lor/index.md) | logisches ODER DEMO-Beispiel |
| [lt](lt/index.md) | kleiner DEMO-Beispiel |
| [ne](ne/index.md) | ungleich ne(wert1,wert2),ne(wert1,wert2,toleranz),ne(wert1,wert2,toleranz,absolut) DEMO-Beispiel |
| [not](not/index.md) | logisches NICHT. Vorsicht ein symbolisches Ergebnis von Maxima liefert not als Prefix-Operator, welcher vom Parser nicht unterstützt wird ( Verwende statt dessen **lnot** ) DEMO-Beispiel |
| [dnf](dnf/index.md) | vollständige disjunktive Normalform eines logischen Ausdrucks |
| [knf](knf/index.md) | vollständige konjunktive Normalform eines logischen Ausdrucks |
| [lmin](lmin/index.md) | minimale disjunktive Form (Quine-McCluskey, KV-Diagramm) |
| [lminknf](lminknf/index.md) | minimale konjunktive Form (Quine-McCluskey, KV-Diagramm) |
