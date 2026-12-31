# Sql – Datenbankaufgaben schreiben, testen und bewerten
Mit dem Plugin **Sql** schreiben Schüler SQL für MySQL, probieren es an einer einsehbaren Datenbank aus und geben den Text ab.
Bewertet wird am Server an mehreren Testdatenbanken mit Teilpunkten. In einer zweiten Art von Aufgaben zeichnen die Schüler ein ER-Diagramm.

**Deutsch** · [English](en/index.md) · [Français](fr/index.md) · [Español](es/index.md)

siehe auch: [Plugins](../index.md)

![SQL-Text, Ergebnis und Tabellen der Datenbank](abfrage.png)

ER-Diagramme entstehen aus einem Dump oder aus `CREATE TABLE`. Schüler können sie auch selbst zeichnen, bewertet werden Tabellen,
Spalten, Schlüssel und Beziehungen.

![ER-Diagramm zeichnen](er-zeichnen.png)

Im Konfigurationsdialog steht links die Aufgabe als Text, in der Mitte die Vorschau. **Musterlösung prüfen** führt alle Tests aus,
auch die versteckten.

![Konfigurationsdialog](konfiguration.png)

## Voraussetzung am Server
Das Plugin läuft in einem eigenen Dienst (`letto-pluginsql`, Image `lettohub/letto-service-plugin-sql`) mit eigenem MySQL-Server. Mit den
Datenbanken von LeTTo hat er keine Verbindung, und jede Datenbank einer Aufgabe wird nach dem Lauf wieder gelöscht. Er wird im Setup unter
*Services aktualisieren* → *Service installieren* eingerichtet und gehört nicht zu den automatisch installierten Diensten: Das Image ist rund
1,4 GB groß, im Betrieb braucht der Dienst rund 600 MB und höchstens 2 GB Speicher. Nach der ersten Installation `letto-question` und
`letto-edit` neu starten, damit das neue Plugin erkannt wird. `PLUGINSQL_MEMORY_LIMIT` (2G) nicht kleiner einstellen, die Rechenzeit begrenzt
`PLUGINSQL_CPUS` (2.0).

<!-- hilfe -->
{% raw %}
Die Schüler schreiben SQL für MySQL, probieren es an einer einsehbaren Datenbank aus und geben den Text ab. Bewertet wird an mehreren Testdatenbanken: Das Ergebnis der letzten Abfrage oder der Zustand der Datenbank nach den Befehlen muss mit der Musterlösung übereinstimmen.

In einer zweiten Art von Aufgaben [zeichnen die Schüler ein ER-Diagramm](#zeichnen).

## Bedienung

- **Ausführen** (Strg+Eingabe) führt den ganzen Text aus, bei markiertem Text nur die Markierung. Jeder Lauf beginnt mit der ursprünglichen Datenbank.
- **Tests** prüft die Lösung an den sichtbaren Testdatenbanken.
- Rechts stehen Inhalt und Struktur der Tabellen, Schlüsselspalten sind unterstrichen.
- Darf der Schüler die Datenbank ändern, zeigt die rechte Seite nach **Ausführen** den neuen Stand der Tabellen.
- **ER-Diagramm** zeigt alle Tabellen mit ihren Beziehungen, **Groß** füllt damit die Seite.
- Beim Tippen erscheinen Vorschläge für Tabellen und Spalten, nach `tabelle.` oder `alias.` nur die passenden Spalten.

## Aufbau der Aufgabe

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

| Abschnitt | Inhalt |
|---|---|
| `struktur` | Tabellen und Views, gelten für alle Datenbanken |
| `datenbank` | Inhalt der Datenbank, die der Schüler sieht |
| `vorlage` | Text, der im Eingabefeld steht. Unverändert abgegeben ergibt sie 0 Punkte. |
| `loesung` | Musterlösung, gelangt nicht lesbar in den Browser |
| `test Name` | Testdatenbank, siehe unten |
| `pruefung Name` | Prüfung am Endzustand, siehe unten |
| `regel Name` | Regel zum Befehl, siehe unten |
| `diagramm` | Lage der Tabellen im ER-Diagramm, siehe unten |
| `hinweis` | Text unter dem Eingabefeld |

## Testdatenbanken

Eine Testdatenbank besteht aus der Struktur und dem Text des Tests. Mit `dazu` enthält sie zusätzlich den Inhalt von `datenbank`. Ein Test ohne Text läuft an der sichtbaren Datenbank. Ohne Abschnitt `test` gibt es einen Punkt für die sichtbare Datenbank.

- `punkte=2`: Punkte des Tests, sonst 1
- `sichtbar`: Der Schüler kann den Test vor der Abgabe ausführen. Alle anderen Tests sind versteckt, ihre Rückmeldung nennt keine Zahlen aus der Datenbank.

**Tipp:** Mindestens ein versteckter Test mit anderen Daten verhindert, dass fest eingetragene Werte als richtig gelten. **Musterlösung prüfen** weist auf Tests hin, die wenig aussagen.

## Aufgaben mit Änderungen

Enthält die Musterlösung keine Abfrage, sondern z. B. `INSERT`, `UPDATE` oder `CREATE TABLE`, wird der Endzustand verglichen: Struktur und Inhalt aller Tabellen und Views müssen stimmen. Die Einstellung `erlaubt` muss die nötigen Befehle freigeben.

```
erlaubt=ändern

=== loesung ===
UPDATE schueler SET klasse='4A' WHERE klasse='3A';

=== test Sichtbare Datenbank | punkte=1 | sichtbar ===

=== test Andere Daten | punkte=2 ===
INSERT INTO schueler VALUES (1,'Eva','3A'), (2,'David','2B');
```

- Verglichen werden Spalten, Datentypen, NULL, Standardwerte, AUTO_INCREMENT, Primär- und Fremdschlüssel, UNIQUE und verlangte Indizes. Die Reihenfolge der Spalten und die Namen der Schlüssel zählen nicht.
- `CHECK`, Trigger und Prozeduren werden nicht verglichen. Ob sie wirken, zeigt eine Prüfung.
- Eine Transaktion ohne `COMMIT` ändert nichts.

## Prüfungen

Eine Prüfung hat eigene Punkte und muss an allen Testdatenbanken stimmen. Sie wird auch dann ausgeführt, wenn ein späterer Befehl des Schülers einen Fehler hat. Gibt es Prüfungen, aber keinen Abschnitt `test`, zählen nur die Prüfungen. Mit `punkte=0` dient ein Test nur als Datenbank für die Prüfungen.

```
=== pruefung Tabelle kurs | punkte=2 | struktur ===
kurs

=== pruefung Unbekannter Schüler | punkte=1 | fehler ===
INSERT INTO kurs (nr, schueler) VALUES (1, 999);

=== pruefung Anzahl je Klasse | punkte=1 ===
SELECT klasse, COUNT(*) FROM schueler GROUP BY klasse;
```

| Überschrift | Inhalt | Erfüllt, wenn |
|---|---|---|
| ohne Zusatz | Abfragen oder Befehle | sie ohne Fehler laufen und dasselbe liefern wie nach der Musterlösung |
| `fehler` | Befehl, z. B. ein `INSERT` | er aus demselben Grund scheitert wie nach der Musterlösung. `fehler=1452,3819` nennt die erlaubten Fehlernummern. |
| `inhalt` | Namen von Tabellen, leer: alle | der Inhalt stimmt |
| `struktur` | Namen von Tabellen, leer: alle | die Struktur stimmt |

Änderungen eines Prüfbefehls werden wieder verworfen, ausgenommen `CREATE`, `ALTER` und `DROP`. Mit `sichtbar` kann der Schüler die Prüfung vor der Abgabe ausführen, sofern es auch einen sichtbaren Test gibt.

## Regeln zum Befehl

```
=== regel Mit Verbund | punkte=1 ===
muss JOIN
ohne UNTERABFRAGE
```

Jede Zeile beginnt mit `muss` oder `ohne`, mehrere Möglichkeiten trennt `oder`: `muss EXISTS oder IN`. Gesucht werden ganze Wörter und Wortfolgen wie `GROUP BY` oder `SELECT *`, Kommentare und Zeichenketten zählen nicht. `UNTERABFRAGE` steht für ein `SELECT` in Klammern.

**Punkte ohne Leistung** gibt es nicht: Regeln und Prüfungen, die auch ohne Lösung erfüllt sind, zählen nur, wenn noch etwas anderes stimmt.

## ER-Diagramm

Das Diagramm entsteht aus den Tabellen der sichtbaren Datenbank, also aus `CREATE TABLE` oder einem geladenen Dump. Beziehungen gibt es nur, wo ein `FOREIGN KEY` steht; eine n:m-Beziehung erscheint als Zwischentabelle. Views fehlen im Diagramm.

| Zeichen am Linienende | Bedeutung |
|---|---|
| Krähenfuß mit Kreis | beliebig viele, auch keiner |
| Strich mit Kreis | höchstens einer. Bei der Zieltabelle, wenn der Fremdschlüssel `NULL` sein darf; bei der Tabelle mit dem Fremdschlüssel, wenn er eindeutig ist (`UNIQUE`, 1:1). |
| zwei Striche | genau einer |

Die Tabellen ordnet das Programm an. Mit **ER-Diagramm** über der Vorschau lassen sie sich verschieben; die Lage steht dann im Abschnitt `diagramm`, je Zeile eine Tabelle: `schueler 0 120`. Tabellen ohne Zeile kommen darunter dazu. **Automatisch anordnen** entfernt den Abschnitt.

### Tabellen im ER-Editor bearbeiten

**ER-Diagramm** über der Vorschau, dann **Bearbeiten …** öffnet den Editor mit den Tabellen der sichtbaren Datenbank, auch aus einem Dump. Tabelle oder Linie anklicken, rechts stehen ihre Eigenschaften.

- **+ Tabelle** und **+ Spalte** legen Neues an. PK = Primärschlüssel, NN = `NOT NULL`, UQ = `UNIQUE`, AI = `AUTO_INCREMENT`. Der Standardwert ist eine Zahl, ein Text oder eine Funktion wie `CURRENT_TIMESTAMP`.
- **+ Beziehung** verbindet zwei Tabellen mit 1 : n, 1 : 1 oder n : m. Die Spalte für den Fremdschlüssel entsteht dabei von selbst; gibt es schon eine mit demselben Namen und Datentyp, wird sie verwendet.
- Für n : m entsteht beim Übernehmen eine Zwischentabelle. Mit **Zwischentabelle jetzt anlegen** kann sie eigene Spalten bekommen.
- **Weitere Angaben**: je Zeile eine Angabe wie in `CREATE TABLE`, z. B. `CHECK (preis > 0)` oder `UNIQUE (vorname, nachname)`.
- **Übernehmen** probiert die Tabellen an MySQL aus und schreibt sie als `CREATE TABLE` in den Abschnitt `struktur`. `INSERT`, Views und Trigger bleiben stehen, Kommentare innerhalb von `CREATE TABLE` gehen verloren. Passt der übrige Text nicht mehr zu den Tabellen, erscheint ein Hinweis. Strg+Z im Text macht alles rückgängig.

Tabellen mit Variablen `{x}` oder `CREATE TABLE … SELECT` lassen sich nur im Text bearbeiten.

### Demodaten

**Demodaten …** erzeugt 1 bis 200 Zeilen je Tabelle, entweder als Inhalt der sichtbaren Datenbank oder als versteckten Test mit anderen Werten. Die Werte richten sich nach Name und Datentyp der Spalte (`vorname`, `plz`, `preis`, `geburtsdatum` …) und erfüllen Schlüssel und `CHECK`-Bedingungen. Personen und Adressen sind erfunden.

## Aufgaben: ER-Diagramm zeichnen {#zeichnen}

Mit `eingabe=diagramm` zeichnet der Schüler Tabellen, Spalten und Beziehungen, SQL schreibt er dabei nicht. **Muster …** fügt eine fertige Aufgabe ein.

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

| Abschnitt | Inhalt |
|---|---|
| `loesung` | Tabellen der Musterlösung als `CREATE TABLE`, auch aus einem Dump. Sie gelangen nicht lesbar in den Browser des Schülers. |
| `vorlage` | Tabellen, mit denen der Schüler beginnt, darf fehlen. Was darin schon stimmt, bringt keine Punkte. |
| `namen` | Erlaubte andere Namen für Tabellen und Spalten, `*` steht für jede Tabelle |
| `hinweis`, `diagramm` | Text unter der Zeichnung, Lage der Tabellen |

Beide Diagramme lassen sich auch zeichnen: **ER-Diagramm** über der Vorschau, dann **Bearbeiten …** für die Musterlösung oder **Vorlage bearbeiten …**.

### Bewertung

`bewertet` nennt die Teile mit ihren Punkten, ohne Zahl einen Punkt. Nicht genannte Teile zählen nicht.

| Teil | Voreinstellung | Verglichen wird |
|---|---|---|
| `tabellen` | 1 | Name der Tabellen |
| `spalten` | 1 | Spalten ohne Fremdschlüssel |
| `schluessel` | 1 | Primärschlüssel je Tabelle |
| `beziehungen` | 1 | welche Tabellen verbunden sind |
| `kardinalitaeten` | 1 | 1 : 1, 1 : n mit Richtung, n : m |
| `pflicht` | 0 | ob die Beziehung fehlen darf (Fremdschlüssel `NULL`) |
| `typen` | 0 | Datentypen, mit `typen=genau` auch die Länge. Nur wenn dieser Teil zählt, sieht der Schüler Datentypen. |

- Jeder Teil gibt anteilig Punkte: richtige Elemente durch verlangte und überzählige.
- Groß- und Kleinschreibung, Umlaute (`ä` = `ae`) und Unterstriche zählen bei Namen nicht. In der Tabelle `kunde` gilt `kunde_id` dasselbe wie `id`.
- Nicht gewertet werden die Lage der Tabellen und die Namen der Fremdschlüssel. Auch der Name einer Zwischentabelle ist frei, wenn ihr Primärschlüssel nur aus Fremdschlüsseln besteht.
- Eine Zwischentabelle ohne eigene Daten und eine gezeichnete n : m-Beziehung sind gleichwertig.
- Hat eine Tabelle einen falschen Namen, aber die richtigen Spalten, fehlt nur der Punkt für den Namen.
- Die Rückmeldung nennt, wie viele Elemente fehlen, aber keine Namen aus der Musterlösung.

**Musterlösung prüfen** weist auf fehlende Primärschlüssel, Tabellen ohne Beziehung und unbekannte Namen hin. **Zeichnung prüfen** bewertet das Diagramm, das gerade in der Vorschau gezeichnet ist. So lässt sich ausprobieren, welche Lösungen gelten.

## Einstellungen am Anfang

| Einstellung | Voreinstellung | Bedeutung |
|---|---|---|
| `eingabe=diagramm` | sql | Der Schüler zeichnet ein ER-Diagramm. Von den anderen Einstellungen gelten dann nur `bewertet` und `typen`. |
| `reihenfolge=ja` | nein | Die Reihenfolge der Zeilen zählt. |
| `spaltennamen=ja` | nein | Die Namen der Spalten müssen stimmen, Groß- und Kleinschreibung ist egal. |
| `spaltenfolge=nein` | ja | Die Spalten dürfen in beliebiger Reihenfolge stehen. |
| `toleranz=0.01` | letzte Stellen | Erlaubte Abweichung bei Zahlen, auch in Prozent: `toleranz=1%` |
| `ausfuehren=nein` | ja | Der Text wird erst nach der Abgabe ausgeführt. |
| `tests=nein` | ja | Das Ergebnis der sichtbaren Tests erscheint erst nach der Abgabe. |
| `diagramm=nein` | ja | Der Schüler sieht kein ER-Diagramm. |
| `erlaubt=lesen, struktur` | lesen | Erlaubte Befehle: `lesen`, `aendern` (INSERT, UPDATE, DELETE), `struktur` (CREATE, ALTER, DROP, Views), `prozeduren` (auch Trigger) |
| `bewertet=inhalt` | je nach Musterlösung | Was die Tests vergleichen: `abfrage`, `inhalt`, `struktur`, auch mehrere |
| `typen=ähnlich` | genau | Datentypen vergleichen: `genau`, `ähnlich` (z. B. `INT` = `BIGINT`, `VARCHAR(40)` = `VARCHAR(50)`) oder `egal` |
| `zeit=2026-03-15 10:00:00` | aktuelle Zeit | Feste Zeit für `NOW()` und `CURDATE()` |

## Variablen

`{name}` wird überall durch den Wert der Variable der Frage ersetzt, z. B. `WHERE preis > {grenze}`.

## Bilder in der Angabe

- `[PIG Sql1 ""]`: Struktur der Datenbank, mit `w60` in 60 % Breite
- `[PIG Sql1 "er"]`: ER-Diagramm, auch `"er ohne-typen"`, `"er ohne-spalten"` oder nur mit einigen Tabellen: `"er schueler klasse"`
- `[PIG Sql1 "inhalt"]`: Inhalt der Tabellen, höchstens 25 Zeilen je Tabelle
- `[PIG Sql1 "inhalt schueler"]`: nur die genannten Tabellen
- `[PIG Sql1 "demo"]`: Eingabefeld zum Ausprobieren ohne Abgabe

Beim Zeichnen eines ER-Diagramms zeigen die Bilder nur die Vorlage, nie die Musterlösung.

## Grenzen

Höchstens 1 MB SQL-Text und rund 10 MB je Datenbank, 5 Sekunden je Lauf, 500 angezeigte und 10 000 bewertete Zeilen. Eine Datei lässt sich mit **Datei laden** übernehmen, auch ein Dump von `mysqldump`. Bei einem Dump mit Tabellen und Daten bleibt der Abschnitt `struktur` leer; weitere Testdatenbanken ergänzen ihn dann mit `dazu`.
{% endraw %}
