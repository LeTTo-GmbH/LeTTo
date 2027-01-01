# Geo – maps

Geo draws maps of the world, the continents and individual countries. Austria also has states and districts, Germany its states and Switzerland its cantons. The map contains only the selected layers, with or without labels.

[Deutsch](../index.md) · **English** · [Français](../fr/index.md) · [Español](../es/index.md)

![Blank map: students drag the cards onto the numbers](../stumme-karte.png)

*Blank map: students drag the cards onto the numbers*

{% raw %}

## Creating a blank map quiz

1. Create a plugin of type <code>Geo</code> in the question, e.g. <code>Geo1</code>.
2. In the configuration dialog choose a template, or select the objects to ask for in the blank map section and try the sub-question in the preview.
3. Insert a sub-question into the question text and assign the plugin <code>Geo1</code> to it. The map is then part of the sub-question, no separate image is needed.
4. The points of the sub-question are divided equally among the targets.
5. For the solution write <code>[PIG Geo1 "lösung"]</code> into the general feedback.

## Settings

Each line contains one setting <code>name = value</code>; a semicolon separates several settings in one line. The names of settings, layers and places are German. Comments start with <code>//</code> and end at the line end or the next semicolon; variables of the question are inserted with <code>{name}</code>. The same settings can be used in the PIG tag and then apply to this image only, e.g. <code>[PIG Geo1 "beschriftung=aus;w50"]</code>.

| Setting | Meaning |
|---|---|
| <code>karte = europa</code> | <code>welt</code>, <code>europa</code>, <code>afrika</code>, <code>asien</code>, <code>nordamerika</code>, <code>südamerika</code>, <code>ozeanien</code>, <code>antarktis</code>, a country, a state (Austria, Germany), a canton or an Austrian district |
| <code>ausschnitt = 12,38,30,48</code> | free section instead of <code>karte</code>: west, south, east, north in degrees |
| <code>ebenen = länder, flüsse</code> | <code>länder</code>, <code>bundesländer</code>, <code>bezirke</code>, <code>hauptstädte</code>, <code>städte</code>, <code>flüsse</code>, <code>seen</code>, <code>meere</code>, <code>gebirge</code>, <code>gipfel</code>, <code>gradnetz</code> (countries, states, districts, capitals, cities, rivers, lakes, seas, mountain ranges, peaks, graticule) |
| <code>beschriftung = aus</code> | labels: <code>an</code>, <code>aus</code> (on, off) or the layers whose names are shown, e.g. <code>beschriftung = länder, meere</code> |
| <code>flüsse = Donau, Inn</code> | show only these objects of the layer; likewise <code>länder</code>, <code>städte</code>, <code>seen</code> … |
| <code>hervorheben = Ungarn, Donau: blau</code> | colour objects: rot, orange, gelb, grün, blau, hellblau, violett, rosa, braun, grau, schwarz, weiß or <code>#rrggbb</code> |
| <code>detail = viel</code> | number of rivers, lakes, cities …: <code>wenig</code>, <code>normal</code>, <code>viel</code>, <code>sehr viel</code> (few, normal, many, very many) |
| <code>farben = einfarbig</code> | all countries in one colour instead of different colours |
| <code>umgebung = aus</code> | leave out countries outside the selected map |
| <code>größe = 800x600</code> | width and height in pixels; without a height it results from the map |
| <code>titel = Europa</code> | heading |
| <code>quelle = aus</code> | hide the data source. Maps of Austria contain data under the licence CC BY 4.0; the source must then be stated elsewhere. |
| <code>w50</code> | display at 50&nbsp;% width |

## Thematic maps

<code>thema</code> colours areas by population or language and shows a legend below the map. Countries with several official languages are striped.

| Setting | Meaning |
|---|---|
| <code>thema = dichte</code> | <code>einwohner</code> (population), <code>dichte</code> (inhabitants per km²), <code>sprachen</code> (official languages) or <code>sprachgruppen</code> (language groups). The layer follows a colon: <code>thema = dichte: bezirke</code>. With <code>thema = einwohner: städte</code> cities are drawn as circles whose area corresponds to the population. For languages the colon is followed by those that get their own colour, at most 8: <code>thema = sprachen: Deutsch, Italienisch</code>. |
| <code>klassen = 50, 100, 200</code> | class limits, also <code>1 Mio, 10 Mio</code> (million); a single number from 2 to 7 is the number of classes. By default Geo chooses round limits. |
| <code>werte = an</code> | value below the name: <code>an</code> (same as the theme), <code>aus</code> (off), <code>einwohner</code>, <code>dichte</code>, <code>sprachen</code> or <code>sprachgruppen</code>, also with a layer and without a theme. Official languages are always shown by default. |
| <code>legende = aus</code> | no legend |

![Thematic map: inhabitants per km² in the districts of Austria](../dichte.png)

*Thematic map: inhabitants per km² in the districts of Austria*

## Configuration dialog

![Configuration dialog with preview](../dialog.png)

*Configuration dialog with preview*

The buttons above the text open fields for map, layers, theme, blank map quiz and appearance. They change only the lines concerned; text and fields are equivalent. The lists of names contain what can be seen on the selected map. Under <b>Blank map quiz</b> the sub-question can be tried out in the preview. Messages, e.g. about unknown names, are shown on a yellow background. Ctrl+Space shows the help for the word at the cursor.

## Blank map quiz

With <code>zuordnen</code> the map shows numbered targets without names. In a plugin sub-question students get cards which they drag onto the map. Instead of dragging they can tap a card and then its target. Small targets can be enlarged with <code>+</code>. Every correctly assigned target counts equally.

| Setting | Meaning |
|---|---|
| <code>zuordnen = hauptstädte: Wien, Rom</code> | targets from one layer; without names (<code>zuordnen = flüsse</code>) all visible ones of the layer, at most 60. With <code>zuordnen = Ungarn, Donau, Alpen</code> Geo finds the layer itself. Several lines add up. |
| <code>zuordnen = sprachen: Österreich, Polen</code> | The cards show a value instead of the name: <code>sprachen</code>, <code>sprachgruppen</code>, <code>einwohner</code> or <code>dichte</code>; with <code>sprachen: länder</code> for all visible countries. Identical cards occur several times and are interchangeable. The map does not reveal the value asked for. |
| <code>ablenker = Mailand, Lyon</code> | additional cards that belong to no target |
| <code>anzahl = 8</code> | ask for only this many targets, chosen at random |
| <code>zufall = {z}</code> | start value for the selection. With a variable of the question each dataset gets different targets. |
| <code>lösung</code> | map with the names instead of the numbers, e.g. in the feedback: <code>[PIG Geo1 "lösung"]</code> |

The layers asked for are not labelled unless <code>beschriftung</code> is given. A name that is asked for never appears on the map.

In print the cards appear below the map as a word list, with a line to fill in for each number; for a submitted answer the assigned names are shown there.

## Examples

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

## Notes

- Names that do not fit are left out; small countries get their country code. Remedy: a larger map or a smaller section.
- Without labels the names are not contained in the source code of the page either.
- The names on the map are German, even if LeTTo is used in another language.
- Borders follow international law: Crimea belongs to Ukraine, Kosovo is a separate state, Cyprus is undivided.
- Population figures are from Wikidata, for some countries from Natural Earth; the year is given below the map. Values are rounded. The languages are the official languages of the whole country, not the distribution of languages.

## Data sources

Natural Earth (public domain); Statistik Austria – data.statistik.gv.at (CC BY 4.0, simplified); Gesamtgewässernetz, Umweltbundesamt/BMLUK (CC BY 4.0, simplified); Wikidata (CC0).

{% endraw %}

[Plugins](../../index.md)
