# Geo – mapas

Geo dibuja mapas del mundo, de los continentes y de países. Austria tiene además sus estados federados y distritos, Alemania sus estados federados y Suiza sus cantones. El mapa contiene solo las capas elegidas, con o sin nombres.

[Deutsch](../index.md) · [English](../en/index.md) · [Français](../fr/index.md) · **Español**

![Mapa mudo: los alumnos arrastran las tarjetas a los números](../stumme-karte.png)

*Mapa mudo: los alumnos arrastran las tarjetas a los números*

{% raw %}

## Crear un mapa mudo

1. Crear en la pregunta un plugin de tipo <code>Geo</code>, p. ej. <code>Geo1</code>.
2. En el diálogo de configuración, elegir una plantilla o seleccionar los objetos en la parte de mapa mudo y probar la subpregunta en la vista previa.
3. Insertar una subpregunta en el enunciado y asignarle el plugin <code>Geo1</code>. El mapa forma parte de la subpregunta, no hace falta una imagen aparte.
4. Los puntos de la subpregunta se reparten por igual entre los objetivos.
5. Para la solución, escribir <code>[PIG Geo1 "lösung"]</code> en la retroalimentación general.

## Ajustes

Cada línea contiene un ajuste <code>nombre = valor</code>; un punto y coma separa varios en una línea. Los nombres de ajustes, capas y lugares están en alemán. Los comentarios empiezan con <code>//</code> y llegan hasta el final de la línea o el siguiente punto y coma; las variables de la pregunta se insertan con <code>{nombre}</code>. Los mismos ajustes pueden estar en la etiqueta PIG y entonces solo valen para esa imagen, p. ej. <code>[PIG Geo1 "beschriftung=aus;w50"]</code>.

| Ajuste | Significado |
|---|---|
| <code>karte = europa</code> | <code>welt</code>, <code>europa</code>, <code>afrika</code>, <code>asien</code>, <code>nordamerika</code>, <code>südamerika</code>, <code>ozeanien</code>, <code>antarktis</code>, un país, un estado federado (Austria, Alemania), un cantón o un distrito austriaco |
| <code>ausschnitt = 12,38,30,48</code> | recorte libre en lugar de <code>karte</code>: oeste, sur, este, norte en grados |
| <code>ebenen = länder, flüsse</code> | <code>länder</code>, <code>bundesländer</code>, <code>bezirke</code>, <code>hauptstädte</code>, <code>städte</code>, <code>flüsse</code>, <code>seen</code>, <code>meere</code>, <code>gebirge</code>, <code>gipfel</code>, <code>gradnetz</code> (países, estados federados, distritos, capitales, ciudades, ríos, lagos, mares, cordilleras, cumbres, meridianos y paralelos) |
| <code>beschriftung = aus</code> | nombres: <code>an</code>, <code>aus</code> (sí, no) o las capas cuyos nombres se muestran, p. ej. <code>beschriftung = länder, meere</code> |
| <code>flüsse = Donau, Inn</code> | mostrar solo estos objetos de la capa; igualmente <code>länder</code>, <code>städte</code>, <code>seen</code> … |
| <code>hervorheben = Ungarn, Donau: blau</code> | colorear objetos: rot, orange, gelb, grün, blau, hellblau, violett, rosa, braun, grau, schwarz, weiß o <code>#rrggbb</code> |
| <code>detail = viel</code> | cantidad de ríos, lagos, ciudades …: <code>wenig</code>, <code>normal</code>, <code>viel</code>, <code>sehr viel</code> (poco, normal, mucho, muchísimo) |
| <code>farben = einfarbig</code> | todos los países en un solo color |
| <code>umgebung = aus</code> | omitir los países fuera del mapa elegido |
| <code>größe = 800x600</code> | ancho y alto en píxeles; sin alto, este resulta del mapa |
| <code>titel = Europa</code> | título |
| <code>quelle = aus</code> | ocultar la fuente de datos. Los mapas de Austria contienen datos con licencia CC BY 4.0; en ese caso hay que citar la fuente en otro lugar. |
| <code>w50</code> | visualización al 50&nbsp;% del ancho |

## Mapas temáticos

<code>thema</code> colorea los territorios según la población o la lengua y muestra una leyenda bajo el mapa. Los países con varias lenguas oficiales aparecen rayados.

| Ajuste | Significado |
|---|---|
| <code>thema = dichte</code> | <code>einwohner</code> (población), <code>dichte</code> (habitantes por km²), <code>sprachen</code> (lenguas oficiales) o <code>sprachgruppen</code> (grupos de lenguas). La capa va tras dos puntos: <code>thema = dichte: bezirke</code>. Con <code>thema = einwohner: städte</code> las ciudades son círculos cuya superficie corresponde a la población. En las lenguas se indican ahí las que tienen color propio, como máximo 8: <code>thema = sprachen: Deutsch, Italienisch</code>. |
| <code>klassen = 50, 100, 200</code> | límites de las clases, también <code>1 Mio, 10 Mio</code> (millones); un solo número de 2 a 7 es la cantidad de clases. Si no se indica, Geo elige límites redondos. |
| <code>werte = an</code> | dato bajo el nombre: <code>an</code> (como el tema), <code>aus</code> (no), <code>einwohner</code>, <code>dichte</code>, <code>sprachen</code> o <code>sprachgruppen</code>, también con capa y sin tema. Las lenguas oficiales se muestran siempre si no se indica nada. |
| <code>legende = aus</code> | sin leyenda |

![Mapa temático: habitantes por km² en los distritos de Austria](../dichte.png)

*Mapa temático: habitantes por km² en los distritos de Austria*

## Diálogo de configuración

![Diálogo de configuración con vista previa](../dialog.png)

*Diálogo de configuración con vista previa*

Los botones sobre el texto abren campos para mapa, capas, tema, mapa mudo y presentación. Solo cambian las líneas afectadas; texto y campos son equivalentes. Las listas de nombres contienen lo que se ve en el mapa elegido. En <b>Mapa mudo</b> se puede probar la subpregunta en la vista previa. Los avisos, p. ej. sobre nombres desconocidos, aparecen sobre fondo amarillo. Ctrl+Espacio muestra la ayuda de la palabra en el cursor.

## Mapa mudo

Con <code>zuordnen</code> el mapa muestra objetivos numerados sin nombres. En una subpregunta del plugin, los alumnos reciben tarjetas que arrastran al mapa. También pueden tocar una tarjeta y después su objetivo. Los objetivos pequeños se amplían con <code>+</code>. Cada objetivo correcto cuenta lo mismo.

| Ajuste | Significado |
|---|---|
| <code>zuordnen = hauptstädte: Wien, Rom</code> | objetivos de una capa; sin nombres (<code>zuordnen = flüsse</code>) todos los visibles, como máximo 60. Con <code>zuordnen = Ungarn, Donau, Alpen</code> Geo busca la capa por sí mismo. Varias líneas se suman. |
| <code>zuordnen = sprachen: Österreich, Polen</code> | Las tarjetas muestran un dato en lugar del nombre: <code>sprachen</code>, <code>sprachgruppen</code>, <code>einwohner</code> o <code>dichte</code>; con <code>sprachen: länder</code> para todos los países visibles. Las tarjetas iguales son intercambiables. El mapa no revela el dato preguntado. |
| <code>ablenker = Mailand, Lyon</code> | tarjetas adicionales que no pertenecen a ningún objetivo |
| <code>anzahl = 8</code> | preguntar solo este número de objetivos, elegidos al azar |
| <code>zufall = {z}</code> | valor inicial de la selección. Con una variable de la pregunta, cada conjunto de datos tiene otros objetivos. |
| <code>lösung</code> | mapa con los nombres en lugar de los números, p. ej. en la retroalimentación: <code>[PIG Geo1 "lösung"]</code> |

Las capas preguntadas no llevan nombres, salvo que se indique <code>beschriftung</code>. Un nombre preguntado nunca aparece en el mapa.

Al imprimir, las tarjetas aparecen bajo el mapa como lista de palabras, con una línea para rellenar por cada número; en una respuesta entregada figuran allí los nombres asignados.

## Ejemplos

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

## Notas

- Los nombres que no caben se omiten; los países pequeños reciben su código. Solución: un mapa más grande o un recorte menor.
- Sin nombres visibles, estos tampoco figuran en el código fuente de la página.
- Los nombres en el mapa están en alemán, aunque LeTTo se use en otro idioma.
- Las fronteras siguen el derecho internacional: Crimea pertenece a Ucrania, Kosovo es un Estado propio, Chipre no está dividida.
- Las cifras de población proceden de Wikidata, en algunos países de Natural Earth; el año figura bajo el mapa. Los valores están redondeados. Las lenguas son las oficiales de todo el país, no su distribución.

## Fuentes de datos

Natural Earth (dominio público); Statistik Austria – data.statistik.gv.at (CC BY 4.0, simplificado); Gesamtgewässernetz, Umweltbundesamt/BMLUK (CC BY 4.0, simplificado); Wikidata (CC0).

{% endraw %}

[Plugins](../../index.md)
