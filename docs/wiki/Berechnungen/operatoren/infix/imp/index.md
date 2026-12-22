# imp

[Zurück zu Berechnungen](../../../index.md)

## Name

`imp` – Infix-Operatoren.

## Detaillierte Beschreibung

Bitweise oder logisches impliziert IMP. Die Parserpriorität beträgt **18**; die Bindung ist infix und **rechtsassoziativ** (`a imp b imp c` = `a imp (b imp c)`).

### Anwendung und Besonderheiten

Die Operatoren des internen Parsers sind teilweise anders als in Maxima definiert. Für eine symbolische Maxima-Berechnung sind gegebenenfalls die entsprechenden Funktionen zu verwenden.

Bei Ganzzahlen wird `(~a) | b` mit BigInteger ohne feste Bitbreite berechnet, daher ergibt `13 imp 10` den Wert **-6**. Bei booleschen Werten gilt die übliche Implikation `!a | b`.

## Syntax

```text
x imp y
```

## Parameterbeschreibung

| Parameter | Beschreibung | Möglicher Datentyp | Optional |
| --- | --- | --- | --- |
| x | Operand bzw. Ausdruck (links). | Zahl / Ausdruck / boolescher Wert je nach Operator | nein |
| y | Operand bzw. Ausdruck (rechts). | Zahl / Ausdruck / boolescher Wert je nach Operator | nein |

## Beispiele

| Ausdruck | Ergebnis |
| --- | --- |
| 13 imp 10 | -6 |
| true imp false | false |

## Demobeispiele

In der bereitgestellten Übersicht ist kein Demobeispiel verlinkt.

## Bildschirmhardcopys

Für dieses Element sind in den bereitgestellten Unterlagen keine Bildschirmhardcopys enthalten.

## Programmrevision

**Verfügbar seit Revision:** Nicht aus den bereitgestellten Unterlagen ermittelbar.

## Datum der letzten Änderung

**Diese Dokumentationsseite:** 22.12.2026

Das Datum der letzten Änderung der Implementierung ist aus den bereitgestellten Dateien nicht ermittelbar.

Bindungsstärken und Schreibweisen aller logischen Operatoren: [Logische Ausdrücke](../../../func/boolesche-boolsche-funktionen/logische-ausdruecke/index.md).

[Zurück zu Berechnungen](../../../index.md)
