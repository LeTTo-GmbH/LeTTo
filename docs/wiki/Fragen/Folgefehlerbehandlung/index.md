# Folgefehlerbehandlung
[Video](https://youtu.be/CbpX537brTM)

LeTTo unterstützt die Behandlung von Folgefehlern. LeTTo rechnet mit nicht korrekten Zwischenergebnissen von Schülern weiter, um Teilpunkte für abgeleitete Ergebnisse vergeben zu können. Das einfache Beispiel demonstriert die Funktion.

Zwei Zahlen x und y sollen addiert werden. Die Summe (x+y) soll verdoppelt werden.

**Fragetext** im [Editor](../../Bibliothek/Editor/index.md):

```text
{x} + {y} = [Q0]

verdopple [Q1]
```

**Datensätze** `x` und `y`, jeweils mit dem Bereich `I1-10`. **Maxima-Feld**:

```text
erg1:x+y
erg2:Q0*2
```

In der Tabelle **Teilfragen** bekommt Q0 den Maxima-Ausdruck `erg1` und Q1 den Ausdruck `erg2`.

![Beispiel Folgefehlerbehandlung im Editor](editor.png)

1. **Fragetext** mit den Datensätzen `{x}`, `{y}` und den Teilfragen `[Q0]`, `[Q1]`
2. **Datensätze** `x` und `y`
3. **Maxima-Feld** – `erg2` rechnet mit der Eingabe `Q0`
4. **Teilfragen** – Q0 mit `erg1`, Q1 mit `erg2`; die Spalte **Lösung** zeigt `2*Q0`

Der Autor des Beispiels verarbeitet mit `Q0` die **Eingabe der Schülerin bzw. des Schülers** bei der Teilfrage Q0 weiter
und berechnet damit das Ergebnis `erg2`. Ein Rechenfehler bei Q0 wird daher nur einmal gewertet:

| Angabe | Eingabe bei Q0 | Eingabe bei Q1 | Beurteilung |
|---|---|---|---|
| 7 + 3 | 11 (falsch) | 22 | Q0 falsch, Q1 **richtig** (Folgefehler: 2 · 11 = 22) |
| 7 + 3 | 10 | 20 | beide richtig |

## Eingaben auch in der Angabe verwenden
Die Eingaben anderer Teilfragen können auch im Angabetext, in Formeln `{=...}` und in Plugins (zB. Bodediagramm im Plot-Plugin) verwendet werden. In der LeTTo-App aktualisieren Schülerinnen und Schüler die Angabe dann mit dem Button „Angabe mit meinen Eingaben aktualisieren“ – siehe [Schülereingaben in der Angabe weiterverwenden](../SchuelereingabenWeiterverwenden/index.md).
