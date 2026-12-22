# equiv

[Zurück zu Berechnungen](../../../index.md)

## Name

`equiv` – Infix-Operatoren.

## Detaillierte Beschreibung

Bitweise oder logische Äquivalenz (wie xnor, aber mit der schwächsten Bindung aller logischen Operatoren). Die Parserpriorität beträgt **16**; die Bindung ist infix, linksassoziativ.

### Anwendung und Besonderheiten

Bei Ganzzahlen bitweise mit BigInteger ohne feste Bitbreite (negierte Ergebnisse sind daher negativ), bei booleschen Werten logisch. Funktionsschreibweise: [bequiv](../../../func/funktionen-fuer-ganzzahlen/bequiv/index.md).

## Syntax

```text
x equiv y
```

## Parameterbeschreibung

| Parameter | Beschreibung | Möglicher Datentyp | Optional |
| --- | --- | --- | --- |
| x | Operand bzw. Ausdruck (links). | Ganzzahl / boolescher Wert | nein |
| y | Operand bzw. Ausdruck (rechts). | Ganzzahl / boolescher Wert | nein |

## Beispiele

| Ausdruck | Ergebnis |
| --- | --- |
| 13 equiv 10 | -8 |
| true equiv false | false |
| a imp b equiv !b imp !a | true (Tautologie) |

## Programmrevision

**Verfügbar seit:** Aufgabe plugin-logic (Dezember 2026).

## Datum der letzten Änderung

**Diese Dokumentationsseite:** 22.12.2026.

Bindungsstärken und Schreibweisen aller logischen Operatoren: [Logische Ausdrücke](../../../func/boolesche-boolsche-funktionen/logische-ausdruecke/index.md).

[Zurück zu Berechnungen](../../../index.md)
