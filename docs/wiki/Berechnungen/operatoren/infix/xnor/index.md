# xnor

[Zurück zu Berechnungen](../../../index.md)

## Name

`xnor` – Infix-Operatoren.

## Detaillierte Beschreibung

Bitweises oder logisches XNOR (negiertes EXKLUSIV-ODER). Die Parserpriorität beträgt **21**; die Bindung ist infix, linksassoziativ.

### Anwendung und Besonderheiten

Bei Ganzzahlen bitweise mit BigInteger ohne feste Bitbreite (negierte Ergebnisse sind daher negativ), bei booleschen Werten logisch. Funktionsschreibweise: [bxnor](../../../func/funktionen-fuer-ganzzahlen/bxnor/index.md).

## Syntax

```text
x xnor y
```

## Parameterbeschreibung

| Parameter | Beschreibung | Möglicher Datentyp | Optional |
| --- | --- | --- | --- |
| x | Operand bzw. Ausdruck (links). | Ganzzahl / boolescher Wert | nein |
| y | Operand bzw. Ausdruck (rechts). | Ganzzahl / boolescher Wert | nein |

## Beispiele

| Ausdruck | Ergebnis |
| --- | --- |
| 13 xnor 10 | -8 |
| true xnor true | true |

## Programmrevision

**Verfügbar seit:** Aufgabe plugin-logic (Dezember 2026).

## Datum der letzten Änderung

**Diese Dokumentationsseite:** 22.12.2026.

Bindungsstärken und Schreibweisen aller logischen Operatoren: [Logische Ausdrücke](../../../func/boolesche-boolsche-funktionen/logische-ausdruecke/index.md).

[Zurück zu Berechnungen](../../../index.md)
