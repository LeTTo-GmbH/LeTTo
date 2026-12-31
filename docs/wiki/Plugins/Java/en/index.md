# Java – writing, running and grading programs
With the plugin **Java** students write programs with several files, run them with input and output directly in LeTTo and test them before
submission. They are graded on the server with output tests, method tests, JUnit, rules and programming style.

[Deutsch](../index.md) · **English** · [Français](../fr/index.md) · [Español](../es/index.md)

![Editor, running and result of the visible tests](../testen.png)

Files written by a program can be viewed after the run.

![Output and written files](../dateien.png)

The configuration dialog has a tab for each part of the question.

![Configuration dialog with the tests](../konfiguration.png)

The printout of a test contains the students' source code and the grading.

## Server requirements
The plugin runs in two containers of its own: `letto-plugincode` (image `lettohub/letto-service-plugin-code`) receives the questions,
`letto-plugincode-java` (image `lettohub/letto-service-plugin-code-java`) runs the programs and has no network access. Install the service in
Setup under *Services aktualisieren* → *Service installieren*; it is not one of the automatically installed services. After the first
installation restart `letto-question` and `letto-edit` so that the new plugin is recognised. Memory is limited by `PLUGINCODE_MEMORY_LIMIT` (600M)
and `PLUGINCODE_JAVA_MEMORY_LIMIT` (2G).

<!-- hilfe -->
{% raw %}
Students write a Java program with one or more files, run it directly in LeTTo and submit it. It is graded on the server with tests, rules and style; the points of the sub-question are divided according to the test points. Without tests, the teacher grades it.

The configuration dialog and the keywords of a question are in German. Students see buttons and messages in their own language. This help uses the German names and explains them in brackets.

## Using the plugin

- **Run** (Ctrl+Enter) compiles and starts the program. Clicking an error message jumps to the line.
- Input goes into the line below the output. **End input** tells the program that nothing more will follow.
- Next to the input you can see whether decimal numbers are entered with a comma or a point.
- **Test** runs the visible tests and shows what was expected.
- **+** creates a new file, for example `Kreis.java`, `geometrie/Kreis.java` or `werte.txt`.
- Files written by the program appear below the output after the run.
- **ZIP** downloads all files, **Reset** restores the template.
- Lines with a grey background and files with a lock are given and cannot be changed.

## Structure of a question

Settings come first, followed by sections that start with `=== name ===`. In the configuration dialog everything can be entered using the tabs; the tab **Text** shows the whole question.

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

### Settings

| Setting | Meaning |
|---|---|
| `zahlen=auto` | number format for input and output: `auto` (the student's language), `komma` (comma) or `punkt` (point) |
| `starten=nein` | program cannot be run before submission |
| `testen=nein` | visible tests cannot be run before submission |
| `neu=nein` | students may not create files of their own |
| `start=geometrie.Main` | start class, only needed if several classes have a `main` |
| `argumente=3 "a b"` | default program arguments |

### Sections

| Section | Content |
|---|---|
| `datei NAME` | file for the students; with `gesperrt` read only, with `unsichtbar` only available to the program |
| `loesung NAME` | sample solution for this file, never readable in the browser |
| `hinweis` | text below the editor |
| `ausgabe NAME` | test with input and output or files |
| `methoden NAME` | test of individual methods |
| `junit KLASSE.java` | your own test class with JUnit 6 |
| `pruefer KLASSE.java` | checking program for output tests |
| `regeln NAME` | required and forbidden language elements, classes and packages |
| `stil NAME` | JavaDoc, names and length of methods |

Files ending in `.java` are compiled, all others are in the working folder when the program starts. Packages are created with folders: `geometrie/Kreis.java` belongs to the package `geometrie`.

Variables of the question are inserted as `{name}` in settings and hint, and as `{{name}}` in files and tests.

### Fill-in programs

If a file contains areas between `// <<<` and `// >>>`, students can only write there:

```
static boolean istPrim(int n) {
    // <<<
    // >>>
}
```

## Tests

The name is followed by the points and, if wanted, `versteckt` (hidden). For hidden tests students only see the name, the hint and the kind of error. `hinweis=` gives a tip when a test fails. Partial points come from several tests, and with methods and JUnit also from within one test.

### Output test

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

Without `soll` (expected), the output of the sample solution applies. Numbers in the input and expected output are written with a point; the plugin adapts them to the number format of the run. With `umrechnen=nein` the input stays as it is.

| Comparison | Meaning |
|---|---|
| `text` | words and numbers, white space is ignored, numbers with tolerance (default) |
| `genau` | every character |
| `zahlen` | only the numbers, the text in between is ignored |
| `enthaelt` | the output contains the expected value |
| `regex` | the output matches the regular expression |
| `programm` | a checking program decides |

With `suche` (search) only certain parts of the output count. Each line is a regular expression; its matches, or the groups in brackets, are compared. All expressions count equally, further matches do no harm:

```
vergleich=zahlen
suche
> (?i)betrag\D*?(-?\d+[.,]\d+)
> (?i)winkel\D*?(-?\d+[.,]\d+)
```

### Files

`datei` puts a different file into the working folder for one test, `ergebnis` compares a file the program should write. Without lines, the file of the sample solution applies.

```
=== ausgabe Andere Noten | punkte 2 | versteckt ===
datei noten.txt
> 1
> 5
ergebnis statistik.txt
```

### Method test

Each line is a call and its result. Without a result the sample solution applies. Statements may precede the last expression:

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

All test methods count equally. Students see the name from `@DisplayName`.

### Checking program

A checking program judges output that is different every time, for example random numbers. Each call of `punkte` is a criterion, its text appears in the feedback.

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

| Method | Result |
|---|---|
| `ausgabe()`, `zeilen()`, `zahlen()` | output of the program as text, lines or numbers |
| `eingabe()`, `argumente()` | input and program arguments of the test |
| `hatDatei(name)`, `datei(name)` | files after the run |
| `rueckgabewert()` | exit code of the program, normally 0 |
| `punkte(1, fulfilled, text)` | criterion with all or no points |
| `punkte(3, 1.5, text)` | criterion with partial points |

## Rules

```
=== regeln Rekursion statt Schleife | punkte 1 ===
verboten=java.util.stream, Arrays.sort
> rekursion >= 1
> schleife = 0
```

`verboten` (forbidden) lists packages, classes and methods. `erlaubt` (allowed) forbids everything else except `java.lang`. If a rule is broken, the program is not run and the submission gets 0 points. With `pflicht` (mandatory) instead of points, this also applies to the lines with language elements.

| Language element | Meaning |
|---|---|
| `for`, `foreach`, `while`, `do`, `schleife` | single kinds of loops or all of them together |
| `if`, `switch`, `bedingt` | branches, `bedingt` is the operator `?:` |
| `break`, `continue`, `try`, `throw`, `lambda`, `feld`, `rekursion` | as the name says, `feld` is the creation of an array, `rekursion` is recursion |
| `vererbung`, `implementiert`, `abstrakt` | classes with `extends`, `implements`, `abstract` |
| `methode`, `konstruktor`, `klasse`, `interface`, `enum`, `record` | number of declarations, optionally with a name: `methode ggt = 1` |
| `aufruf NAME` | calls of a method, for example `aufruf Math.sqrt = 0` |
| `wort NAME` | keyword or name in the source code, without comments and strings |

## Style

| Setting | Meaning |
|---|---|
| `javadoc=` | `klassen`, `konstruktoren`, `methoden`, `parameter`, `rueckgabe` (return), `felder` (fields), `ausnahmen` (exceptions) or `ja`, `nein` |
| `main=ja`, `privat=ja` | `main` and private parts need a comment as well |
| `woerter=2` | minimum number of words in a description, with 0 the name is enough |
| `namen=` | `klassen`, `methoden`, `variablen`, `konstanten`, `pakete` or `ja`, `nein` |
| `formelzeichen=ja` | short variable names such as U or R1 are allowed |
| `erlaubt=X_neu` | names that are allowed anyway |
| `zeilen=40`, `ebenen=4`, `unbenutzt=ja` | maximum length and nesting of a method, unused variables |

Only what students can change is checked. Rules and style count only if at least some of the tests succeed.

## Checking the question

**Aufgabe prüfen** (check question) in the tab **Prüfen** grades the sample solution and the unchanged template with all tests. The sample solution should get all points, the template none. Submitting the template unchanged always gives 0 points.

## Comparing submissions

In the results of a test, click the heading of the question and choose **Compare student submissions**. The most similar pairs are at the top, matching parts have the same colour in both programs.

- The structure of the programs is compared. Different names, formatting, comments and a different order of methods make no difference, and the given code does not count.
- The result is only a hint and does not change any points. In small exercises, correct solutions are often alike anyway; such pairs are marked **little code**. The **usual similarity** of all pairs helps to judge the values.
- Empty, unchanged and unreadable submissions are not compared, nor are several attempts by the same person with each other.
- Only the submissions of this test are compared. The plugin receives no names and stores nothing.

## Questions from the SourceCode plugin {#sourcecode}

In the plugin of the question, change the type from `SourceCode` to `Java` and open the configuration dialog: sample solution, tests, keywords, allowed classes and points are taken over, and after saving the question is stored in the new format. The name of the plugin stays the same and the text of the question does not change. In the tab **Aufgabe** you can do the same with pasted text using **Aus dem Plugin SourceCode**.

The tab **Prüfen** shows what was not taken over. Then select **Aufgabe prüfen** there, because the new plugin is stricter: wrong programs no longer get points for style alone.

## Source code in the question text

`[PIG name ""]` shows all visible files, `[PIG name "Main.java"]` only one of them, with `w60` at 60% of the width. `[PIG name "demo"]` is a program to try out without submission.

## Limits

- A program has no access to the network and can only use its own working folder.
- Grading allows 5 seconds of computing time and 64 MB of memory; when run with input, a program runs for at most two minutes.
- Windows (Swing, JavaFX) are not possible.
- A question has at most 40 files, 60 tests and 200 method calls.
{% endraw %}
