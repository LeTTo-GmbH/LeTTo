# knf

[Zurück zu Berechnungen](../../../index.md) · [Weitere Funktionen dieser Gruppe](../index.md)

## Name

`knf` – boolesche(boolsche) Funktionen.

## Detaillierte Beschreibung

Vollständige konjunktive Normalform (UND aller Maxterme) eines logischen Ausdrucks.

### Anwendung und Besonderheiten

Ist der Parameter kein symbolischer Ausdruck, sondern schon `true` oder `false`, wird er unverändert geliefert. Die Variablen werden alphabetisch (natürliche Reihenfolge, `x2` vor `x10`) sortiert; die erste Variable ist das höchstwertige Bit der Zeilennummer der Wahrheitstabelle. Das Ergebnis ist ein symbolischer Ausdruck in der Parser-Syntax (`!`, `&`, `|`) und kann z. B. als Lösung mit der Zieleinheit `symbolboolsch` verwendet werden. Höchstens 10 Variablen. Eine Tautologie liefert `true`.

## Syntax

```text
knf(ausdruck)
```

## Parameterbeschreibung

| Parameter | Beschreibung | Möglicher Datentyp | Optional |
|---|---|---|---|
| `ausdruck` | logischer Ausdruck mit Variablen | Ausdruck | nein |

## Beispiele

| Ausdruck | Ergebnis |
| --- | --- |
| `knf(a xor b)` | <code>(a&#124;b)&amp;(!a&#124;!b)</code> |
| <code>knf(a&#124;!a)</code> | `true` |

## Demobeispiele

Noch kein Demobeispiel vorhanden.

## Programmrevision

**Verfügbar seit:** Aufgabe plugin-logic (Dezember 2026).

## Datum der letzten Änderung

**Diese Dokumentationsseite:** 22.12.2026.

## Grundlage

Java-Implementierung `CalculateLogicFunctions.java` und `at.letto.math.logic.LogicFunctions` (letto-math).

Siehe auch [Logische Ausdrücke](../logische-ausdruecke/index.md).

[Zurück zu Berechnungen](../../../index.md)
