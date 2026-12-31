# Sql – writing, testing and grading database questions
With the plugin **Sql** students write SQL for MySQL, try it out on a database they can inspect and submit the text.
It is graded on the server on several test databases with partial points. In a second kind of question students draw an ER diagram.

[Deutsch](../index.md) · **English** · [Français](../fr/index.md) · [Español](../es/index.md)

![SQL text, result and tables of the database](../abfrage.png)

ER diagrams are generated from a dump or from `CREATE TABLE`. Students can also draw them; tables, columns, keys and relationships are graded.

![Drawing an ER diagram](../er-zeichnen.png)

In the configuration dialog the question is on the left as text, with the preview in the middle. **Musterlösung prüfen** (check sample
solution) runs all tests, including the hidden ones.

![Configuration dialog](../konfiguration.png)

## Server requirements
The plugin runs in a service of its own (`letto-pluginsql`, image `lettohub/letto-service-plugin-sql`) with its own MySQL server. It has no
connection to the LeTTo databases, and every database of a question is deleted after the run. Install it in Setup using the function for
installing a service. It is not installed automatically: the image is about 1.4 GB, and in operation the service needs about 600 MB and at
most 2 GB of memory. After the first installation restart `letto-question` and `letto-edit` so that the new plugin is recognised.
Do not set `PLUGINSQL_MEMORY_LIMIT` (2G) lower; `PLUGINSQL_CPUS` (2.0) limits the computing time.

<!-- hilfe -->
{% raw %}
Students write SQL for MySQL, try it out on a database they can inspect and submit the text. It is graded on several test databases: the result of the last query, or the state of the database after the commands, must match the sample solution.

In a second kind of question [students draw an ER diagram](#zeichnen).

The plugin's buttons, messages and keywords are in German. This help uses the German names and explains them in brackets.

## Using the plugin

- **Ausführen** (run, Ctrl+Enter) executes the whole text, or only the selection if text is selected. Every run starts with the original database.
- **Tests** checks the solution on the visible test databases.
- The right-hand side shows the contents and structure of the tables; key columns are underlined.
- If students are allowed to change the database, the right-hand side shows the new state of the tables after **Ausführen**.
- **ER-Diagramm** shows all tables with their relationships, **Groß** (large) makes it fill the page.
- Suggestions for tables and columns appear while typing; after `tabelle.` or `alias.` only the matching columns.

## Structure of a question

```
reihenfolge=ja

=== struktur ===
CREATE TABLE schueler (id INT PRIMARY KEY, name VARCHAR(50), klasse VARCHAR(10));

=== datenbank ===
INSERT INTO schueler VALUES (1,'Anna','3A'), (2,'Ben','3B');

=== vorlage ===
SELECT

=== loesung ===
SELECT name FROM schueler WHERE klasse='3A' ORDER BY name;

=== test Sichtbare Datenbank | punkte=1 | sichtbar ===

=== test Andere Daten | punkte=2 ===
INSERT INTO schueler VALUES (1,'Eva','3A'), (2,'David','3A');
```

| Section | Content |
|---|---|
| `struktur` | tables and views, used for all databases |
| `datenbank` | contents of the database the student sees |
| `vorlage` | text that is already in the input field. Submitted unchanged it gives 0 points. |
| `loesung` | sample solution, never readable in the browser |
| `test Name` | test database, see below |
| `pruefung Name` | check of the final state, see below |
| `regel Name` | rule for the command, see below |
| `diagramm` | position of the tables in the ER diagram, see below |
| `hinweis` | text below the input field |

## Test databases

A test database consists of the structure and the text of the test. With `dazu` (in addition) it also contains the contents of `datenbank`. A test without text runs on the visible database. Without any `test` section there is one point for the visible database.

- `punkte=2`: points for the test, otherwise 1
- `sichtbar` (visible): students can run the test before submitting. All other tests are hidden, and their feedback does not reveal any numbers from the database.

**Tip:** At least one hidden test with different data prevents hard-coded values from being accepted. **Musterlösung prüfen** (check sample solution) points out tests that tell you little.

## Questions that change data

If the sample solution contains no query but, for example, `INSERT`, `UPDATE` or `CREATE TABLE`, the final state is compared: structure and contents of all tables and views must match. The setting `erlaubt` must permit the commands that are needed.

```
erlaubt=ändern

=== loesung ===
UPDATE schueler SET klasse='4A' WHERE klasse='3A';

=== test Sichtbare Datenbank | punkte=1 | sichtbar ===

=== test Andere Daten | punkte=2 ===
INSERT INTO schueler VALUES (1,'Eva','3A'), (2,'David','2B');
```

- Columns, data types, NULL, default values, AUTO_INCREMENT, primary and foreign keys, UNIQUE and required indexes are compared. The order of the columns and the names of the keys do not matter.
- `CHECK`, triggers and procedures are not compared. A check (`pruefung`) shows whether they work.
- A transaction without `COMMIT` changes nothing.

## Checks

A check (`pruefung`) has its own points and must be correct on all test databases. It is also run if a later command of the student fails. If there are checks but no `test` section, only the checks count. With `punkte=0` a test merely serves as a database for the checks.

```
=== pruefung Tabelle kurs | punkte=2 | struktur ===
kurs

=== pruefung Unbekannter Schüler | punkte=1 | fehler ===
INSERT INTO kurs (nr, schueler) VALUES (1, 999);

=== pruefung Anzahl je Klasse | punkte=1 ===
SELECT klasse, COUNT(*) FROM schueler GROUP BY klasse;
```

| Heading | Content | Passed if |
|---|---|---|
| no addition | queries or commands | they run without errors and return the same as after the sample solution |
| `fehler` (error) | command, e.g. an `INSERT` | it fails for the same reason as after the sample solution. `fehler=1452,3819` lists the permitted error numbers. |
| `inhalt` (contents) | names of tables, empty: all | the contents match |
| `struktur` (structure) | names of tables, empty: all | the structure matches |

Changes made by a check command are discarded, except for `CREATE`, `ALTER` and `DROP`. With `sichtbar` students can run the check before submitting, provided there is also a visible test.

## Rules for the command

```
=== regel Mit Verbund | punkte=1 ===
muss JOIN
ohne UNTERABFRAGE
```

Each line starts with `muss` (must contain) or `ohne` (without); `oder` (or) separates alternatives: `muss EXISTS oder IN`. The search is for whole words and sequences such as `GROUP BY` or `SELECT *`; comments and strings do not count. `UNTERABFRAGE` (subquery) stands for a `SELECT` in parentheses.

There are **no points for nothing**: rules and checks that are fulfilled even without a solution only count if something else is correct as well.

## ER diagram

The diagram is generated from the tables of the visible database, that is from `CREATE TABLE` or a loaded dump. Relationships only exist where there is a `FOREIGN KEY`; an n:m relationship appears as a junction table. Views are not shown.

| Symbol at the end of the line | Meaning |
|---|---|
| crow's foot with circle | any number, including none |
| bar with circle | at most one. At the target table if the foreign key may be `NULL`; at the table with the foreign key if it is unique (`UNIQUE`, 1:1). |
| two bars | exactly one |

The tables are arranged automatically. With **ER-Diagramm** above the preview they can be moved; their position is then stored in the section `diagramm`, one table per line: `schueler 0 120`. Tables without a line are added below. **Automatisch anordnen** (arrange automatically) removes the section.

### Editing tables in the ER editor

**ER-Diagramm** above the preview and then **Bearbeiten …** (edit) opens the editor with the tables of the visible database, including those from a dump. Click a table or line to see its properties on the right.

- **+ Tabelle** (table) and **+ Spalte** (column) add new elements. PK = primary key, NN = `NOT NULL`, UQ = `UNIQUE`, AI = `AUTO_INCREMENT`. The default value is a number, a text or a function such as `CURRENT_TIMESTAMP`.
- **+ Beziehung** (relationship) connects two tables with 1 : n, 1 : 1 or n : m. The column for the foreign key is created automatically; if there is already one with the same name and data type, it is used.
- For n : m a junction table is created when the changes are applied. With **Zwischentabelle jetzt anlegen** (create junction table now) it can be given columns of its own.
- **Weitere Angaben** (further clauses): one clause per line as in `CREATE TABLE`, e.g. `CHECK (preis > 0)` or `UNIQUE (vorname, nachname)`.
- **Übernehmen** (apply) tries the tables out in MySQL and writes them as `CREATE TABLE` into the section `struktur`. `INSERT`, views and triggers are kept, comments inside `CREATE TABLE` are lost. A note appears if the remaining text no longer matches the tables. Ctrl+Z in the text undoes everything.

Tables with variables `{x}` or `CREATE TABLE … SELECT` can only be edited in the text.

### Demo data

**Demodaten …** (demo data) generates 1 to 200 rows per table, either as contents of the visible database or as a hidden test with different values. The values depend on the name and data type of the column (`vorname`, `plz`, `preis`, `geburtsdatum` …) and satisfy keys and `CHECK` conditions. People and addresses are fictitious.

## Questions: drawing an ER diagram {#zeichnen}

With `eingabe=diagramm` students draw tables, columns and relationships and do not write any SQL. **Muster …** (template) inserts a complete question.

```
eingabe=diagramm
bewertet=tabellen 2, spalten, schluessel, beziehungen 2, kardinalitaeten

=== vorlage ===
CREATE TABLE kunde (knr INT PRIMARY KEY, name VARCHAR(50));

=== loesung ===
CREATE TABLE kunde (knr INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE bestellung (bnr INT PRIMARY KEY, datum DATE, knr INT NOT NULL,
    FOREIGN KEY (knr) REFERENCES kunde (knr));

=== namen ===
bestellung = auftrag, order
kunde.knr = nummer
*.id = nr
```

| Section | Content |
|---|---|
| `loesung` | tables of the sample solution as `CREATE TABLE`, also from a dump. They are never readable in the student's browser. |
| `vorlage` | tables the student starts with, may be omitted. Whatever is already correct in it gives no points. |
| `namen` | other permitted names for tables and columns, `*` stands for any table |
| `hinweis`, `diagramm` | text below the drawing, position of the tables |

Both diagrams can also be drawn: **ER-Diagramm** above the preview, then **Bearbeiten …** for the sample solution or **Vorlage bearbeiten …** for the starting diagram.

### Grading

`bewertet` (graded) lists the parts with their points; without a number a part is worth one point. Parts that are not listed do not count.

| Part | Default | What is compared |
|---|---|---|
| `tabellen` | 1 | names of the tables |
| `spalten` | 1 | columns except foreign keys |
| `schluessel` | 1 | primary key of each table |
| `beziehungen` | 1 | which tables are connected |
| `kardinalitaeten` | 1 | 1 : 1, 1 : n with direction, n : m |
| `pflicht` | 0 | whether the relationship is optional (foreign key `NULL`) |
| `typen` | 0 | data types, with `typen=genau` also the length. Students only see data types if this part counts. |

- Each part gives points proportionally: correct elements divided by required plus surplus elements.
- Upper and lower case, umlauts (`ä` = `ae`) and underscores in names do not matter. In the table `kunde`, `kunde_id` is the same as `id`.
- The position of the tables and the names of the foreign keys are not graded. The name of a junction table is also free if its primary key consists only of foreign keys.
- A junction table without data of its own and a drawn n : m relationship are equivalent.
- If a table has a wrong name but the right columns, only the point for the name is lost.
- The feedback tells how many elements are missing, but no names from the sample solution.

**Musterlösung prüfen** points out missing primary keys, tables without relationships and unknown names. **Zeichnung prüfen** (check drawing) grades the diagram currently drawn in the preview, so you can try out which solutions are accepted.

## Settings at the beginning

| Setting | Default | Meaning |
|---|---|---|
| `eingabe=diagramm` | sql | Students draw an ER diagram. Of the other settings only `bewertet` and `typen` then apply. |
| `reihenfolge=ja` | nein | The order of the rows counts. |
| `spaltennamen=ja` | nein | The names of the columns must match, regardless of upper and lower case. |
| `spaltenfolge=nein` | ja | The columns may be in any order. |
| `toleranz=0.01` | last digits | Permitted deviation for numbers, also in percent: `toleranz=1%` |
| `ausfuehren=nein` | ja | The text is only executed after submission. |
| `tests=nein` | ja | The result of the visible tests only appears after submission. |
| `diagramm=nein` | ja | Students do not see an ER diagram. |
| `erlaubt=lesen, struktur` | lesen | Permitted commands: `lesen` (read), `aendern` (INSERT, UPDATE, DELETE), `struktur` (CREATE, ALTER, DROP, views), `prozeduren` (procedures, also triggers) |
| `bewertet=inhalt` | depends on the sample solution | What the tests compare: `abfrage` (query), `inhalt` (contents), `struktur` (structure), also several |
| `typen=ähnlich` | genau | Comparing data types: `genau` (exact), `ähnlich` (similar, e.g. `INT` = `BIGINT`, `VARCHAR(40)` = `VARCHAR(50)`) or `egal` (ignore) |
| `zeit=2026-03-15 10:00:00` | current time | Fixed time for `NOW()` and `CURDATE()` |

`ja` means yes, `nein` means no.

## Variables

`{name}` is replaced everywhere by the value of the question's variable, e.g. `WHERE preis > {grenze}`.

## Images in the question text

- `[PIG Sql1 ""]`: structure of the database, with `w60` at 60 % width
- `[PIG Sql1 "er"]`: ER diagram, also `"er ohne-typen"` (without types), `"er ohne-spalten"` (without columns) or with some tables only: `"er schueler klasse"`
- `[PIG Sql1 "inhalt"]`: contents of the tables, at most 25 rows per table
- `[PIG Sql1 "inhalt schueler"]`: only the tables listed
- `[PIG Sql1 "demo"]`: input field for trying things out, without submission

For questions where an ER diagram is drawn, the images only show the starting diagram, never the sample solution.

## Limits

At most 1 MB of SQL text and about 10 MB per database, 5 seconds per run, 500 displayed and 10 000 graded rows. A file can be loaded with **Datei laden** (load file), including a dump created by `mysqldump`. With a dump containing tables and data, the section `struktur` stays empty; further test databases then extend it with `dazu`.
{% endraw %}
