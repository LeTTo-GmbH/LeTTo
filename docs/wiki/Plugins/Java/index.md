# Java – Programme schreiben, starten und bewerten
Mit dem Plugin **Java** schreiben Schüler Programme mit mehreren Dateien, starten sie mit Ein- und Ausgabe direkt in LeTTo und testen sie
vor der Abgabe. Bewertet wird am Server mit Ausgabetests, Methodentests, JUnit, Regeln und Programmierstil.

**Deutsch** · [English](en/index.md) · [Français](fr/index.md) · [Español](es/index.md)

siehe auch: [Plugins](../index.md), [SourceCode](../CodeCheck/index.md) (bisheriges Plugin)

![Editor, Starten und Ergebnis der sichtbaren Tests](testen.png)

Dateien, die ein Programm schreibt, lassen sich nach dem Lauf ansehen.

![Ausgabe und geschriebene Dateien](dateien.png)

Im Konfigurationsdialog gibt es für jeden Teil der Aufgabe einen Tab.

![Konfigurationsdialog mit den Tests](konfiguration.png)

Im Ausdruck eines Tests stehen der Quelltext der Schüler und die Bewertung.

## Voraussetzung am Server
Das Plugin läuft in zwei eigenen Containern: `letto-plugincode` (Image `lettohub/letto-service-plugin-code`) nimmt die Aufgaben an,
`letto-plugincode-java` (Image `lettohub/letto-service-plugin-code-java`) führt die Programme aus und hat keinen Zugang zum Netzwerk. Der
Dienst wird im Setup unter *Services aktualisieren* → *Service installieren* eingerichtet und gehört nicht zu den automatisch installierten
Diensten. Nach der ersten Installation `letto-question` und `letto-edit` neu starten, damit das neue Plugin erkannt wird. Den Speicher begrenzen
`PLUGINCODE_MEMORY_LIMIT` (600M) und `PLUGINCODE_JAVA_MEMORY_LIMIT` (2G).

<!-- hilfe -->
{% raw %}
Die Schüler schreiben ein Java-Programm mit einer oder mehreren Dateien, starten es direkt in LeTTo und geben es ab. Bewertet wird am Server mit Tests, Regeln und Stil, die Punkte der Teilfrage teilen sich nach den Testpunkten auf. Ohne Tests bewertet die Lehrperson.

## Bedienung

- **Starten** (Strg+Eingabe) übersetzt und startet das Programm. Ein Klick auf eine Fehlermeldung springt zur Zeile.
- Eingaben kommen in die Zeile unter der Ausgabe. **Eingabe beenden** teilt dem Programm mit, dass nichts mehr kommt.
- Neben der Eingabe steht, ob Kommazahlen mit Komma oder Punkt einzugeben sind.
- **Testen** führt die sichtbaren Tests aus und zeigt, was erwartet war.
- **+** legt eine neue Datei an, zum Beispiel `Kreis.java`, `geometrie/Kreis.java` oder `werte.txt`.
- Dateien, die das Programm schreibt, erscheinen nach dem Lauf unter der Ausgabe.
- **ZIP** lädt alle Dateien herunter, **Zurücksetzen** stellt die Vorlage wieder her.
- Grau hinterlegte Zeilen und Dateien mit Schloss sind vorgegeben und lassen sich nicht ändern.

## Aufbau der Aufgabe

Oben stehen die Einstellungen, danach folgen Abschnitte, die mit `=== name ===` beginnen. Im Konfigurationsdialog lässt sich alles über die Tabs eingeben, der Tab **Text** zeigt die ganze Aufgabe.

```
zahlen=auto

=== datei Main.java ===
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
    }
}

=== loesung Main.java ===
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.print("Radius: ");
        double r = sc.nextDouble();
        System.out.printf("Umfang: %.2f%n", 2 * r * Math.PI);
    }
}

=== ausgabe Radius 2.5 | punkte 1 ===
eingabe
> 2.5

=== ausgabe Kleiner Radius | punkte 2 | versteckt ===
hinweis=Rechne mit double, nicht mit int.
eingabe
> 0.75
```

### Einstellungen

| Einstellung | Bedeutung |
|---|---|
| `zahlen=auto` | Zahlenformat bei Eingabe und Ausgabe: `auto` (Sprache des Schülers), `komma` oder `punkt` |
| `starten=nein` | Programm vor der Abgabe nicht ausführbar |
| `testen=nein` | sichtbare Tests vor der Abgabe nicht ausführbar |
| `neu=nein` | Schüler dürfen keine eigenen Dateien anlegen |
| `start=geometrie.Main` | Startklasse, nötig nur bei mehreren Klassen mit `main` |
| `argumente=3 "a b"` | vorbelegte Programmargumente |

### Abschnitte

| Abschnitt | Inhalt |
|---|---|
| `datei NAME` | Datei für die Schüler; mit dem Zusatz `gesperrt` nur lesbar, mit `unsichtbar` nur für das Programm da |
| `loesung NAME` | Musterlösung zu dieser Datei, gelangt nie lesbar in den Browser |
| `hinweis` | Text unter dem Editor |
| `ausgabe NAME` | Test mit Eingabe und Ausgabe oder Dateien |
| `methoden NAME` | Test einzelner Methoden |
| `junit KLASSE.java` | eigene Testklasse mit JUnit 6 |
| `pruefer KLASSE.java` | Prüfprogramm für Ausgabetests |
| `regeln NAME` | verlangte und verbotene Sprachmittel, Klassen und Pakete |
| `stil NAME` | JavaDoc, Namen und Länge der Methoden |

Dateien mit der Endung `.java` werden übersetzt, alle anderen liegen beim Start im Arbeitsordner. Pakete entstehen durch Ordner: `geometrie/Kreis.java` gehört zum Paket `geometrie`.

Variablen der Frage werden in Einstellungen und Hinweis als `{name}` eingesetzt, in Dateien und Tests als `{{name}}`.

### Lückenprogramme

Enthält eine Datei Bereiche zwischen `// <<<` und `// >>>`, können die Schüler nur dort schreiben:

```
static boolean istPrim(int n) {
    // <<<
    // >>>
}
```

## Tests

Hinter dem Namen stehen die Punkte und auf Wunsch `versteckt`. Von versteckten Tests erfahren die Schüler nur Name, Hinweis und Art des Fehlers. Mit `hinweis=` bekommt ein gescheiterter Test einen Tipp. Teilpunkte entstehen durch mehrere Tests, bei Methoden und JUnit auch innerhalb eines Tests.

### Ausgabetest

```
=== ausgabe Zwei Zahlen | punkte 2 ===
vergleich=text
toleranz=0,1%
argumente=3 "a b"
eingabe
> 2.5
> 4
soll
> Summe: 6.5
```

Ohne `soll` gilt die Ausgabe der Musterlösung. Zahlen in Eingabe und Soll stehen mit Punkt, das Plugin passt sie an das Zahlenformat des Laufes an. Mit `umrechnen=nein` bleibt die Eingabe, wie sie ist.

| Vergleich | Bedeutung |
|---|---|
| `text` | Wörter und Zahlen, Leerraum ist egal, Zahlen mit Toleranz (Vorgabe) |
| `genau` | jedes Zeichen |
| `zahlen` | nur die Zahlen, der Text dazwischen ist egal |
| `enthaelt` | die Ausgabe enthält den Sollwert |
| `regex` | die Ausgabe passt zum regulären Ausdruck |
| `programm` | ein Prüfprogramm entscheidet |

Mit `suche` zählen nur bestimmte Stellen der Ausgabe. Je Zeile steht ein regulärer Ausdruck, verglichen werden seine Fundstellen oder die Gruppen in Klammern. Jeder Ausdruck zählt gleich viel, weitere Fundstellen stören nicht:

```
vergleich=zahlen
suche
> (?i)betrag\D*?(-?\d+[.,]\d+)
> (?i)winkel\D*?(-?\d+[.,]\d+)
```

### Dateien

`datei` legt für einen Test eine andere Datei in den Arbeitsordner, `ergebnis` vergleicht eine Datei, die das Programm schreiben soll. Ohne Zeilen gilt die Datei der Musterlösung.

```
=== ausgabe Andere Noten | punkte 2 | versteckt ===
datei noten.txt
> 1
> 5
ergebnis statistik.txt
```

### Methodentest

Je Zeile ein Aufruf und das Ergebnis. Ohne Ergebnis gilt die Musterlösung. Vor dem letzten Ausdruck dürfen Anweisungen stehen:

```
=== methoden Größter gemeinsamer Teiler | punkte 3 ===
> Main.ggt(12, 18) => 6
> Main.ggt(1071, 462)
> int[] a = {3, 1, 2}; Main.sortiere(a); a => [1, 2, 3]
```

### JUnit

```
=== junit KreisTest.java | punkte 5 | versteckt ===
import org.junit.jupiter.api.*;
import static org.junit.jupiter.api.Assertions.*;

class KreisTest {
    @Test @DisplayName("Fläche für Radius 1")
    void eins() { assertEquals(Math.PI, new Kreis(1).flaeche(), 1e-6); }
}
```

Alle Testmethoden zählen gleich viel. Die Schüler sehen den Namen aus `@DisplayName`.

### Prüfprogramm

Ein Prüfprogramm beurteilt Ausgaben, die jedes Mal anders sind, zum Beispiel Zufallszahlen. Jeder Aufruf von `punkte` ist ein Kriterium, sein Text steht in der Rückmeldung.

```
=== pruefer LottoPruefer.java ===
class LottoPruefer {
    static void pruefe(Pruefung p) {
        p.punkte(1, p.zahlen().size() == 6, "Es sind sechs Zahlen.");
        p.punkte(1, p.zahlen().stream().allMatch(z -> z >= 1 && z <= 45), "Alle Zahlen liegen zwischen 1 und 45.");
    }
}

=== ausgabe Ziehung | punkte 2 ===
vergleich=programm
```

| Methode | Ergebnis |
|---|---|
| `ausgabe()`, `zeilen()`, `zahlen()` | Ausgabe des Programms als Text, Zeilen oder Zahlen |
| `eingabe()`, `argumente()` | Eingabe und Programmargumente des Tests |
| `hatDatei(name)`, `datei(name)` | Dateien nach dem Lauf |
| `rueckgabewert()` | Rückgabewert des Programms, normal 0 |
| `punkte(1, erfüllt, text)` | Kriterium mit vollen oder keinen Punkten |
| `punkte(3, 1.5, text)` | Kriterium mit Teilpunkten |

## Regeln

```
=== regeln Rekursion statt Schleife | punkte 1 ===
verboten=java.util.stream, Arrays.sort
> rekursion >= 1
> schleife = 0
```

`verboten` nennt Pakete, Klassen und Methoden. `erlaubt` verbietet alles andere außer `java.lang`. Bei einem Verstoß läuft das Programm nicht und die Abgabe bekommt 0 Punkte. Mit dem Zusatz `pflicht` statt Punkten gilt das auch für die Zeilen mit Sprachmitteln.

| Sprachmittel | Bedeutung |
|---|---|
| `for`, `foreach`, `while`, `do`, `schleife` | einzelne Schleifenarten oder alle zusammen |
| `if`, `switch`, `bedingt` | Verzweigungen, `bedingt` ist der Operator `?:` |
| `break`, `continue`, `try`, `throw`, `lambda`, `feld`, `rekursion` | wie im Namen, `feld` ist das Anlegen eines Arrays |
| `vererbung`, `implementiert`, `abstrakt` | Klassen mit `extends`, `implements`, `abstract` |
| `methode`, `konstruktor`, `klasse`, `interface`, `enum`, `record` | Anzahl der Deklarationen, auf Wunsch mit Name: `methode ggt = 1` |
| `aufruf NAME` | Aufrufe einer Methode, zum Beispiel `aufruf Math.sqrt = 0` |
| `wort NAME` | Schlüsselwort oder Name im Quelltext, ohne Kommentare und Texte |

## Stil

| Einstellung | Bedeutung |
|---|---|
| `javadoc=` | `klassen`, `konstruktoren`, `methoden`, `parameter`, `rueckgabe`, `felder`, `ausnahmen` oder `ja`, `nein` |
| `main=ja`, `privat=ja` | auch `main` und private Teile brauchen einen Kommentar |
| `woerter=2` | Mindestlänge einer Beschreibung, bei 0 genügt der Name |
| `namen=` | `klassen`, `methoden`, `variablen`, `konstanten`, `pakete` oder `ja`, `nein` |
| `formelzeichen=ja` | kurze Variablennamen wie U oder R1 sind erlaubt |
| `erlaubt=X_neu` | Namen, die trotzdem erlaubt sind |
| `zeilen=40`, `ebenen=4`, `unbenutzt=ja` | größte Länge und Verschachtelung einer Methode, ungenutzte Variablen |

Geprüft wird nur, was die Schüler ändern können. Regeln und Stil zählen erst, wenn zumindest ein Teil der Tests gelingt.

## Aufgabe prüfen

**Aufgabe prüfen** im Tab **Prüfen** bewertet die Musterlösung und die unveränderte Vorlage mit allen Tests. Die Musterlösung sollte alle Punkte erreichen, die Vorlage keine. Wer die Vorlage unverändert abgibt, bekommt immer 0 Punkte.

## Abgaben vergleichen

In den Ergebnissen eines Tests auf die Überschrift der Frage klicken und **Abgaben der Schüler vergleichen** wählen. Die ähnlichsten Paare stehen oben, gleiche Stellen sind in beiden Programmen in derselben Farbe markiert.

- Verglichen wird der Aufbau der Programme. Andere Namen, Formatierung, Kommentare und eine andere Reihenfolge der Methoden ändern daran nichts, die Vorgabe der Aufgabe zählt nicht mit.
- Das Ergebnis ist nur ein Hinweis und ändert keine Punkte. Bei kleinen Aufgaben sind richtige Lösungen oft von selbst gleich, solche Paare tragen den Vermerk **wenig Code**. Zum Einordnen dient die **übliche Ähnlichkeit** aller Paare.
- Leere, unveränderte und nicht lesbare Abgaben werden nicht verglichen, mehrere Versuche derselben Person nicht untereinander.
- Verglichen werden nur die Abgaben dieses Tests. Das Plugin bekommt keine Namen und speichert nichts.

## Aufgaben aus dem Plugin SourceCode {#sourcecode}

Beim Plugin der Frage den Typ von `SourceCode` auf `Java` ändern und den Konfigurationsdialog öffnen: Musterlösung, Tests, Schlüsselwörter, erlaubte Klassen und Punkte werden übernommen, nach **Speichern** steht die Aufgabe im neuen Format. Der Name des Plugins bleibt gleich, der Text der Frage ändert sich nicht. Im Tab **Aufgabe** geht dasselbe über **Aus dem Plugin SourceCode** mit eingefügtem Text.

Was nicht übernommen wurde, zeigt der Tab **Prüfen**. Dort danach **Aufgabe prüfen** wählen, weil das neue Plugin strenger ist: Falsche Programme bekommen keine Punkte mehr für Stil allein.

## Quelltext in der Angabe

`[PIG name ""]` zeigt alle sichtbaren Dateien, `[PIG name "Main.java"]` nur eine davon, mit `w60` in 60 % der Breite. `[PIG name "demo"]` ist ein Programm zum Ausprobieren ohne Abgabe.

## Grenzen

- Ein Programm hat keinen Zugriff auf das Netzwerk und nur auf seinen eigenen Arbeitsordner.
- Bei der Bewertung sind 5 Sekunden Rechenzeit und 64 MB Speicher erlaubt, beim Starten mit Eingabe läuft ein Programm höchstens zwei Minuten.
- Fenster (Swing, JavaFX) sind nicht möglich.
- Eine Aufgabe hat höchstens 40 Dateien, 60 Tests und 200 Methodenaufrufe.
{% endraw %}
