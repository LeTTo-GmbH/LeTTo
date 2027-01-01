# Geo – Landkarten

Geo zeichnet Landkarten der Welt, der Kontinente und einzelner Staaten. Für Österreich gibt es auch Bundesländer und Bezirke, für Deutschland die Bundesländer und für die Schweiz die Kantone. Die Karte enthält nur die gewählten Ebenen, mit oder ohne Beschriftung.

**Deutsch** · [English](en/index.md) · [Français](fr/index.md) · [Español](es/index.md)

![Stumme Karte: Schüler ziehen die Kärtchen auf die Nummern](stumme-karte.png)

*Stumme Karte: Schüler ziehen die Kärtchen auf die Nummern*

{% raw %}

## Stumme Karte erstellen

1. In der Frage ein Plugin vom Typ <code>Geo</code> anlegen, z. B. <code>Geo1</code>.
2. Im Konfigurationsdialog eine Vorlage wählen oder unter <b>Stumme Karte</b> die gefragten Objekte auswählen und die Teilfrage in der Vorschau ausprobieren.
3. In der Angabe eine Teilfrage einfügen und ihr als Plugin <code>Geo1</code> zuweisen. Die Karte steht dann in der Teilfrage, ein eigenes Bild ist nicht nötig.
4. Die Punkte der Teilfrage verteilen sich gleichmäßig auf die Ziele.
5. Für die Lösung <code>[PIG Geo1 "lösung"]</code> in das allgemeine Feedback schreiben.

## Einstellungen

Jede Zeile enthält eine Einstellung <code>name = wert</code>; mehrere in einer Zeile trennt ein Strichpunkt. Kommentare beginnen mit <code>//</code> und reichen bis zum Zeilenende oder nächsten Strichpunkt, Variablen der Frage werden mit <code>{name}</code> eingesetzt. Dieselben Einstellungen können im PIG-Tag stehen und gelten dann nur für dieses Bild, z. B. <code>[PIG Geo1 "beschriftung=aus;w50"]</code>.

| Einstellung | Bedeutung |
|---|---|
| <code>karte = europa</code> | <code>welt</code>, <code>europa</code>, <code>afrika</code>, <code>asien</code>, <code>nordamerika</code>, <code>südamerika</code>, <code>ozeanien</code>, <code>antarktis</code>, ein Staat, ein Bundesland (Österreich, Deutschland), ein Kanton oder ein österreichischer Bezirk |
| <code>ausschnitt = 12,38,30,48</code> | freier Ausschnitt statt <code>karte</code>: West, Süd, Ost, Nord in Grad |
| <code>ebenen = länder, flüsse</code> | <code>länder</code>, <code>bundesländer</code>, <code>bezirke</code>, <code>hauptstädte</code>, <code>städte</code>, <code>flüsse</code>, <code>seen</code>, <code>meere</code>, <code>gebirge</code>, <code>gipfel</code>, <code>gradnetz</code> |
| <code>beschriftung = aus</code> | <code>an</code>, <code>aus</code> oder die Ebenen, deren Namen gezeigt werden, z. B. <code>beschriftung = länder, meere</code> |
| <code>flüsse = Donau, Inn</code> | nur diese Objekte der Ebene zeigen; ebenso <code>länder</code>, <code>städte</code>, <code>seen</code> … |
| <code>hervorheben = Ungarn, Donau: blau</code> | Objekte färben: rot, orange, gelb, grün, blau, hellblau, violett, rosa, braun, grau, schwarz, weiß oder <code>#rrggbb</code> |
| <code>detail = viel</code> | Anzahl der Flüsse, Seen, Städte …: <code>wenig</code>, <code>normal</code>, <code>viel</code>, <code>sehr viel</code> |
| <code>farben = einfarbig</code> | alle Länder in einer Farbe statt verschiedener Farben |
| <code>umgebung = aus</code> | Länder außerhalb der gewählten Karte weglassen |
| <code>größe = 800x600</code> | Breite und Höhe in Pixel; ohne Höhe ergibt sie sich aus der Karte |
| <code>titel = Europa</code> | Überschrift |
| <code>quelle = aus</code> | Angabe der Datenquelle ausblenden. Karten von Österreich enthalten Daten mit der Lizenz CC BY 4.0; dann muss die Quelle an anderer Stelle genannt werden. |
| <code>w50</code> | Anzeige mit 50&nbsp;% der Breite |

## Thematische Karten

<code>thema</code> färbt Flächen nach Einwohnern oder Sprachen und zeigt unter der Karte eine Legende. Länder mit mehreren Amtssprachen sind gestreift.

| Einstellung | Bedeutung |
|---|---|
| <code>thema = dichte</code> | <code>einwohner</code>, <code>dichte</code> (Einwohner pro km²), <code>sprachen</code> (Amtssprachen) oder <code>sprachgruppen</code>. Nach einem Doppelpunkt steht die Ebene: <code>thema = dichte: bezirke</code>. Mit <code>thema = einwohner: städte</code> werden Städte als Kreise gezeichnet, deren Fläche den Einwohnern entspricht. Bei Sprachen stehen dort jene, die eine eigene Farbe bekommen, höchstens 8: <code>thema = sprachen: Deutsch, Italienisch</code>. |
| <code>klassen = 50, 100, 200</code> | Grenzen der Klassen, auch <code>1 Mio, 10 Mio</code>; eine einzelne Zahl von 2 bis 7 ist die Anzahl der Klassen. Ohne Angabe wählt Geo runde Grenzen. |
| <code>werte = an</code> | Wert unter dem Namen: <code>an</code> (wie das Thema), <code>aus</code>, <code>einwohner</code>, <code>dichte</code>, <code>sprachen</code> oder <code>sprachgruppen</code>, auch mit Ebene und ohne Thema. Amtssprachen stehen ohne Angabe immer auf der Karte. |
| <code>legende = aus</code> | keine Legende |

![Thematische Karte: Einwohner pro km² in den Bezirken Österreichs](dichte.png)

*Thematische Karte: Einwohner pro km² in den Bezirken Österreichs*

## Konfigurationsdialog

![Konfigurationsdialog mit Vorschau](dialog.png)

*Konfigurationsdialog mit Vorschau*

Die Knöpfe über dem Text öffnen Felder für Karte, Ebenen, Thema, stumme Karte und Darstellung. Sie ändern nur die betroffenen Zeilen; Text und Felder sind gleichwertig. Die Namenslisten enthalten, was auf der gewählten Karte zu sehen ist. Unter <b>Stumme Karte</b> lässt sich die Teilfrage in der Vorschau ausprobieren. Gelb hinterlegt stehen Hinweise, z. B. zu unbekannten Namen. Strg+Leertaste zeigt im Text die Hilfe zum Wort an der Schreibmarke.

## Stumme Karte

Mit <code>zuordnen</code> zeigt die Karte nummerierte Ziele ohne Namen. In einer Plugin-Teilfrage bekommen Schülerinnen und Schüler dazu Kärtchen, die sie auf die Karte ziehen. Statt zu ziehen können sie auch Kärtchen und Ziel nacheinander antippen. Kleine Ziele lassen sich mit <code>+</code> vergrößern. Jedes richtig zugeordnete Ziel zählt gleich viel.

| Einstellung | Bedeutung |
|---|---|
| <code>zuordnen = hauptstädte: Wien, Rom</code> | Ziele aus einer Ebene; ohne Namen (<code>zuordnen = flüsse</code>) alle sichtbaren der Ebene, höchstens 60. Mit <code>zuordnen = Ungarn, Donau, Alpen</code> sucht Geo die Ebene selbst. Mehrere Zeilen ergänzen einander. |
| <code>zuordnen = sprachen: Österreich, Polen</code> | Auf den Kärtchen steht statt des Namens eine Angabe: <code>sprachen</code>, <code>sprachgruppen</code>, <code>einwohner</code> oder <code>dichte</code>; mit <code>sprachen: länder</code> für alle sichtbaren Länder. Gleiche Kärtchen kommen mehrfach vor und sind austauschbar. Die Karte verrät die gefragte Angabe nicht. |
| <code>ablenker = Mailand, Lyon</code> | zusätzliche Kärtchen, die zu keinem Ziel gehören |
| <code>anzahl = 8</code> | nur so viele Ziele fragen, zufällig ausgewählt |
| <code>zufall = {z}</code> | Startwert für die Auswahl. Mit einer Variablen der Frage bekommt jeder Datensatz andere Ziele. |
| <code>lösung</code> | Karte mit den Namen statt der Nummern, z. B. im Feedback: <code>[PIG Geo1 "lösung"]</code> |

Die gefragten Ebenen sind nicht beschriftet, außer <code>beschriftung</code> ist angegeben. Ein gesuchter Name erscheint nie auf der Karte.

Im Druck stehen unter der Karte die Kärtchen als Wortliste und zu jeder Nummer eine Zeile zum Ausfüllen; bei einer abgegebenen Antwort stehen dort die zugeordneten Namen.

## Beispiele

```text
karte = europa
ebenen = länder, hauptstädte, seen
```

```text
karte = österreich
ebenen = länder, bundesländer, hauptstädte, flüsse, seen
```

```text
karte = europa
ebenen = länder, flüsse, meere
beschriftung = aus
hervorheben = Ungarn
```

```text
karte = europa
ebenen = länder
zuordnen = hauptstädte: Wien, Rom, Paris, Madrid
ablenker = Mailand, Lyon
```

```text
karte = österreich
zuordnen = flüsse
anzahl = 6
zufall = {z}
```

```text
karte = europa
ebenen = länder
thema = sprachen
```

```text
karte = österreich
ebenen = bundesländer, bezirke
thema = dichte: bezirke
klassen = 50, 100, 200, 500
```

```text
karte = europa
ebenen = länder
zuordnen = einwohner: Österreich, Polen, Spanien
```

## Hinweise

- Namen, für die kein Platz ist, bleiben weg; kleine Staaten bekommen ihr Länderkürzel. Abhilfe: größere Karte oder kleinerer Ausschnitt.
- Ohne Beschriftung sind die Namen auch im Quelltext der Seite nicht enthalten.
- Die Namen auf der Karte sind deutsch, auch wenn LeTTo in einer anderen Sprache verwendet wird.
- Grenzen sind völkerrechtlich dargestellt: Krim bei der Ukraine, Kosovo als eigener Staat, Zypern ungeteilt.
- Einwohnerzahlen stammen aus Wikidata, für einzelne Staaten aus Natural Earth; das Jahr steht unter der Karte. Werte sind gerundet. Genannt sind die Amtssprachen des ganzen Landes, nicht die Verbreitung der Sprachen.

## Datenquellen

Natural Earth (gemeinfrei); Statistik Austria – data.statistik.gv.at (CC BY 4.0, vereinfacht); Gesamtgewässernetz, Umweltbundesamt/BMLUK (CC BY 4.0, vereinfacht); Wikidata (CC0).

{% endraw %}

[Plugins](../index.md)
