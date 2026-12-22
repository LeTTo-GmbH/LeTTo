# nor

[Zurück zu Berechnungen](../../../index.md)

## Name

`nor` – Infix-Operatoren.

## Detaillierte Beschreibung

Bitweises oder logisches NOR (negiertes ODER). Die Parserpriorität beträgt **20**; die Bindung ist infix, linksassoziativ.

### Anwendung und Besonderheiten

Bei Ganzzahlen bitweise mit BigInteger ohne feste Bitbreite (negierte Ergebnisse sind daher negativ), bei booleschen Werten logisch. Funktionsschreibweise: [bnor](../../../func/funktionen-fuer-ganzzahlen/bnor/index.md).

## Syntax

```text
x nor y
```

## Parameterbeschreibung

| Parameter | Beschreibung | Möglicher Datentyp | Optional |
| --- | --- | --- | --- |
| x | Operand bzw. Ausdruck (links). | Ganzzahl / boolescher Wert | nein |
| y | Operand bzw. Ausdruck (rechts). | Ganzzahl / boolescher Wert | nein |

## Beispiele

| Ausdruck | Ergebnis |
| --- | --- |
| 13 nor 10 | -16 |
| false nor false | true |

## Programmrevision

**Verfügbar seit:** Aufgabe plugin-logic (Dezember 2026).

## Datum der letzten Änderung

**Diese Dokumentationsseite:** 22.12.2026.

Bindungsstärken und Schreibweisen aller logischen Operatoren: [Logische Ausdrücke](../../../func/boolesche-boolsche-funktionen/logische-ausdruecke/index.md).

[Zurück zu Berechnungen](../../../index.md)
