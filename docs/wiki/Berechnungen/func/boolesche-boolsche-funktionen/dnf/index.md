# dnf

[Zurück zu Berechnungen](../../../index.md) · [Weitere Funktionen dieser Gruppe](../index.md)

## Name

`dnf` – boolesche(boolsche) Funktionen.

## Detaillierte Beschreibung

Vollständige disjunktive Normalform (ODER aller Minterme) eines logischen Ausdrucks.

### Anwendung und Besonderheiten

Ist der Parameter kein symbolischer Ausdruck, sondern schon `true` oder `false`, wird er unverändert geliefert. Die Variablen werden alphabetisch (natürliche Reihenfolge, `x2` vor `x10`) sortiert; die erste Variable ist das höchstwertige Bit der Zeilennummer der Wahrheitstabelle. Das Ergebnis ist ein symbolischer Ausdruck in der Parser-Syntax (`!`, `&`, `|`) und kann z. B. als Lösung mit der Zieleinheit `symbolboolsch` verwendet werden. Höchstens 10 Variablen. Eine Kontradiktion liefert `false`.

## Syntax

```text
dnf(ausdruck)
```

## Parameterbeschreibung

| Parameter | Beschreibung | Möglicher Datentyp | Optional |
|---|---|---|---|
| `ausdruck` | logischer Ausdruck mit Variablen | Ausdruck | nein |

## Beispiele

| Ausdruck | Ergebnis |
| --- | --- |
| `dnf(a imp b)` | <code>!a&amp;!b&#124;!a&amp;b&#124;a&amp;b</code> |
| `dnf(a&!a)` | `false` |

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
