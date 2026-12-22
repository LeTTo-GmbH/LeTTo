# bequiv

[Zurück zu Berechnungen](../../../index.md) · [Weitere Funktionen dieser Gruppe](../index.md)

## Name

`bequiv` – Funktionen für Ganzzahlen.

## Detaillierte Beschreibung

Bitweise bzw. logische Äquivalenz zweier Werte (gleich wie XNOR mit zwei Parametern).

### Anwendung und Besonderheiten

Bei Ganzzahlen wird bitweise mit BigInteger ohne feste Bitbreite gerechnet; die Negation liefert daher negative Zahlen (Zweierkomplement, `~x = -x-1`). Bei booleschen Werten wird logisch gerechnet. Als Operator heißt die Verknüpfung ohne vorangestelltes `b`; die Funktionsnamen beginnen mit `b`, weil ein Name im Parser nicht zugleich Operator und Funktion sein kann. Die Funktion erwartet genau 2 Argumente.

## Syntax

```text
bequiv(wert1, wert2)
```

## Parameterbeschreibung

| Parameter | Beschreibung | Möglicher Datentyp | Optional |
|---|---|---|---|
| `wert1` | Ganzzahl oder boolescher Wert | Zahl / boolescher Wert | nein |
| `wert2` | Ganzzahl oder boolescher Wert | Zahl / boolescher Wert | nein |

## Beispiele

| Ausdruck | Ergebnis |
| --- | --- |
| `bequiv(13,10)` | -8 |
| `bequiv(true,false)` | false |
| `13 equiv 10` | -8 |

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
