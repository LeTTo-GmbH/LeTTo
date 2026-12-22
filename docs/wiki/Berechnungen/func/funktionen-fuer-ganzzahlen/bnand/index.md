# bnand

[Zurück zu Berechnungen](../../../index.md) · [Weitere Funktionen dieser Gruppe](../index.md)

## Name

`bnand` – Funktionen für Ganzzahlen.

## Detaillierte Beschreibung

Bitweises bzw. logisches NAND: Negation des UND aller Parameter.

### Anwendung und Besonderheiten

Bei Ganzzahlen wird bitweise mit BigInteger ohne feste Bitbreite gerechnet; die Negation liefert daher negative Zahlen (Zweierkomplement, `~x = -x-1`). Bei booleschen Werten wird logisch gerechnet. Als Operator heißt die Verknüpfung ohne vorangestelltes `b`; die Funktionsnamen beginnen mit `b`, weil ein Name im Parser nicht zugleich Operator und Funktion sein kann.

## Syntax

```text
bnand(wert1, wert2, ...)
```

## Parameterbeschreibung

| Parameter | Beschreibung | Möglicher Datentyp | Optional |
|---|---|---|---|
| `wert1` | Ganzzahl oder boolescher Wert | Zahl / boolescher Wert | nein |
| `wert2, ...` | weitere Werte | Zahl / boolescher Wert | ja, beliebig oft |

## Beispiele

| Ausdruck | Ergebnis |
| --- | --- |
| `bnand(13,10)` | -9 |
| `bnand(true,true,false)` | true |
| `13 nand 10` | -9 |

## Demobeispiele

Noch kein Demobeispiel vorhanden.

## Programmrevision

**Verfügbar seit:** Aufgabe plugin-logic (Dezember 2026).

## Datum der letzten Änderung

**Diese Dokumentationsseite:** 22.12.2026.

## Grundlage

Java-Implementierung `CalculateBitOperators.java` (letto-math).

Siehe auch [Logische Ausdrücke](../logische-ausdruecke/index.md).

[Zurück zu Berechnungen](../../../index.md)
