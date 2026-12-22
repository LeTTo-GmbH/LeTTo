# lmin

[Zurück zu Berechnungen](../../../index.md) · [Weitere Funktionen dieser Gruppe](../index.md)

## Name

`lmin` – boolesche(boolsche) Funktionen.

## Detaillierte Beschreibung

Minimale disjunktive Form (Summe von Produkten) eines logischen Ausdrucks – entspricht den Schleifen um die Einsen im KV-Diagramm.

### Anwendung und Besonderheiten

Die Minimierung erfolgt nach Quine-McCluskey mit dem Petrick-Verfahren: zuerst möglichst wenige Terme, bei Gleichstand möglichst wenige Literale. Gibt es mehrere gleichwertige Minimallösungen, wird eine davon geliefert. Höchstens 16 Variablen (bei sehr großen Funktionen wird eine gierige Näherung verwendet). Ist der Parameter kein symbolischer Ausdruck, sondern schon `true` oder `false`, wird er unverändert geliefert. Die Variablen werden alphabetisch (natürliche Reihenfolge, `x2` vor `x10`) sortiert; die erste Variable ist das höchstwertige Bit der Zeilennummer der Wahrheitstabelle. Das Ergebnis ist ein symbolischer Ausdruck in der Parser-Syntax (`!`, `&`, `|`) und kann z. B. als Lösung mit der Zieleinheit `symbolboolsch` verwendet werden.

## Syntax

```text
lmin(ausdruck)
```

## Parameterbeschreibung

| Parameter | Beschreibung | Möglicher Datentyp | Optional |
|---|---|---|---|
| `ausdruck` | logischer Ausdruck mit Variablen | Ausdruck | nein |

## Beispiele

| Ausdruck | Ergebnis |
| --- | --- |
| <code>lmin(a&amp;b&#124;a&amp;!b&#124;!a&amp;b)</code> | <code>a&#124;b</code> |
| <code>lmin(a&amp;b&#124;!a&amp;c&#124;b&amp;c)</code> | <code>a&amp;b&#124;!a&amp;c</code> |
| <code>lmin(a&#124;!a)</code> | `true` |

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
