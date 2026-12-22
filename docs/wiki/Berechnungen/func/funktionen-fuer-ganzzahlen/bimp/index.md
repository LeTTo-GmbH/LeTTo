# bimp

[Zurück zu Berechnungen](../../../index.md) · [Weitere Funktionen dieser Gruppe](../index.md)

## Name

`bimp` – Funktionen für Ganzzahlen.

## Detaillierte Beschreibung

Implikation zweier Werte: bitweise bei Ganzzahlen, logisch bei booleschen Werten (`wert1 imp wert2` = `!wert1 | wert2`).

### Anwendung und Besonderheiten

Bei Ganzzahlen wird `(~a) | b` mit BigInteger ohne feste Bitbreite berechnet. Daher liefert `bimp(13,10)` den Wert **-6** (`~13 = …11110010`, ODER `1010` ergibt `…11111010` = -6), nicht 10 wie bei einer festen Breite von 4 Bit. Bei booleschen Parametern gilt die übliche Implikation `!a || b` (seit Dezember 2026; davor lieferte der Code fälschlich NOR).

Die Implementierung erwartet genau 2 Argumente.

## Syntax

```text
bimp(wert1, wert2)
```

## Parameterbeschreibung

| Parameter | Beschreibung | Möglicher Datentyp | Optional |
|---|---|---|---|
| `wert1` | Wert bzw. Ausdruck für die Berechnung. | Zahl / Ausdruck | nein |
| `wert2` | Wert bzw. Ausdruck für die Berechnung. | Zahl / Ausdruck | nein |

## Beispiele

| Ausdruck | Ergebnis |
| --- | --- |
| `bimp(13,10)` | -6 |
| `bimp(false,false)` | true |
| `bimp(true,false)` | false |

## Demobeispiele

In der bereitgestellten Übersicht ist kein Demobeispiel verlinkt.

## Bildschirmhardcopys

Für dieses Element sind in den bereitgestellten Unterlagen keine Bildschirmhardcopys enthalten.

## Programmrevision

**Verfügbar seit Revision:** Nicht aus den bereitgestellten Unterlagen ermittelbar.

## Datum der letzten Änderung

**Diese Dokumentationsseite:** 22.12.2026

Das Datum der letzten Änderung der Implementierung ist aus den bereitgestellten Dateien nicht ermittelbar.

## Grundlage

Parameterreferenz und Übersicht „Berechnungen“; Java-Implementierung `CalculateBitOperators.java`, Klasse `IMP`.

[Zurück zu Berechnungen](../../../index.md)
