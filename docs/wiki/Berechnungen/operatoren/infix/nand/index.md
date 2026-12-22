# nand

[Zurück zu Berechnungen](../../../index.md)

## Name

`nand` – Infix-Operatoren.

## Detaillierte Beschreibung

Bitweises oder logisches NAND (negiertes UND). Die Parserpriorität beträgt **22**; die Bindung ist infix, linksassoziativ.

### Anwendung und Besonderheiten

Bei Ganzzahlen bitweise mit BigInteger ohne feste Bitbreite (negierte Ergebnisse sind daher negativ), bei booleschen Werten logisch. Funktionsschreibweise: [bnand](../../../func/funktionen-fuer-ganzzahlen/bnand/index.md). `a nand b nand c` bedeutet `(a nand b) nand c`, nicht `!(a&b&c)`.

## Syntax

```text
x nand y
```

## Parameterbeschreibung

| Parameter | Beschreibung | Möglicher Datentyp | Optional |
| --- | --- | --- | --- |
| x | Operand bzw. Ausdruck (links). | Ganzzahl / boolescher Wert | nein |
| y | Operand bzw. Ausdruck (rechts). | Ganzzahl / boolescher Wert | nein |

## Beispiele

| Ausdruck | Ergebnis |
| --- | --- |
| 13 nand 10 | -9 |
| true nand true | false |

## Programmrevision

**Verfügbar seit:** Aufgabe plugin-logic (Dezember 2026).

## Datum der letzten Änderung

**Diese Dokumentationsseite:** 22.12.2026.

Bindungsstärken und Schreibweisen aller logischen Operatoren: [Logische Ausdrücke](../../../func/boolesche-boolsche-funktionen/logische-ausdruecke/index.md).

[Zurück zu Berechnungen](../../../index.md)
