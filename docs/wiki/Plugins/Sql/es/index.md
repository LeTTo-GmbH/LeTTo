# Sql – escribir, probar y evaluar preguntas de bases de datos
Con el plugin **Sql** el alumnado escribe SQL para MySQL, lo prueba en una base de datos que puede consultar y entrega el texto.
Se evalúa en el servidor en varias bases de prueba con puntos parciales. En un segundo tipo de pregunta se dibuja un diagrama ER.

[Deutsch](../index.md) · [English](../en/index.md) · [Français](../fr/index.md) · **Español**

![Texto SQL, resultado y tablas de la base de datos](../abfrage.png)

Los diagramas ER se generan a partir de un volcado o de `CREATE TABLE`. También se pueden dibujar; se evalúan tablas, columnas, claves y relaciones.

![Dibujar un diagrama ER](../er-zeichnen.png)

En el cuadro de configuración, la pregunta aparece a la izquierda como texto y la vista previa en el centro. **Musterlösung prüfen**
(comprobar la solución modelo) ejecuta todos los tests, también los ocultos.

![Cuadro de configuración](../konfiguration.png)

## Requisitos del servidor
El plugin funciona en un servicio propio (`letto-pluginsql`, imagen `lettohub/letto-service-plugin-sql`) con su propio servidor MySQL. No tiene
conexión con las bases de datos de LeTTo, y cada base de datos de una pregunta se borra después de la ejecución. Se instala en el Setup con la
función para instalar un servicio. No se instala automáticamente: la imagen ocupa unos 1,4 GB y el servicio necesita unos 600 MB, como máximo
2 GB de memoria. Después de la primera instalación hay que reiniciar `letto-question` y `letto-edit` para que se reconozca el nuevo plugin.
No reduzca `PLUGINSQL_MEMORY_LIMIT` (2G); `PLUGINSQL_CPUS` (2.0) limita el tiempo de cálculo.

<!-- hilfe -->
{% raw %}
El alumnado escribe SQL para MySQL, lo prueba en una base de datos que puede consultar y entrega el texto. Se evalúa en varias bases de prueba: el resultado de la última consulta, o el estado de la base después de los comandos, debe coincidir con la solución modelo.

En un segundo tipo de pregunta, [el alumnado dibuja un diagrama ER](#zeichnen).

Los botones, los mensajes y las palabras clave del plugin están en alemán. Esta ayuda utiliza los nombres alemanes y los explica entre paréntesis.

## Uso

- **Ausführen** (ejecutar, Ctrl+Intro) ejecuta todo el texto, o solo la selección si hay texto seleccionado. Cada ejecución empieza con la base de datos original.
- **Tests** comprueba la solución en las bases de prueba visibles.
- A la derecha aparecen el contenido y la estructura de las tablas; las columnas clave están subrayadas.
- Si se permite modificar la base de datos, la parte derecha muestra el nuevo estado de las tablas después de **Ausführen**.
- **ER-Diagramm** muestra todas las tablas con sus relaciones; **Groß** (grande) lo muestra a toda página.
- Al escribir se sugieren tablas y columnas; después de `tabelle.` o `alias.`, solo las columnas correspondientes.

## Estructura de una pregunta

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

| Sección | Contenido |
|---|---|
| `struktur` | tablas y vistas, válidas para todas las bases de datos |
| `datenbank` | contenido de la base de datos que ve el alumnado |
| `vorlage` | texto que ya está en el campo de entrada. Entregado sin cambios da 0 puntos. |
| `loesung` | solución modelo, nunca legible en el navegador |
| `test Name` | base de prueba, véase más abajo |
| `pruefung Name` | comprobación del estado final, véase más abajo |
| `regel Name` | regla sobre el comando, véase más abajo |
| `diagramm` | posición de las tablas en el diagrama ER, véase más abajo |
| `hinweis` | texto debajo del campo de entrada |

## Bases de prueba

Una base de prueba consta de la estructura y del texto del test. Con `dazu` (además) contiene también el contenido de `datenbank`. Un test sin texto se ejecuta en la base visible. Sin ninguna sección `test`, la base visible vale un punto.

- `punkte=2`: puntos del test, si no 1
- `sichtbar` (visible): el test se puede ejecutar antes de la entrega. Todos los demás tests están ocultos y su respuesta no revela ningún número de la base de datos.

**Consejo:** al menos un test oculto con otros datos evita que se acepten valores escritos a mano. **Musterlösung prüfen** (comprobar la solución modelo) señala los tests poco significativos.

## Preguntas con modificaciones

Si la solución modelo no contiene ninguna consulta, sino por ejemplo `INSERT`, `UPDATE` o `CREATE TABLE`, se compara el estado final: la estructura y el contenido de todas las tablas y vistas deben coincidir. El ajuste `erlaubt` debe permitir los comandos necesarios.

```
erlaubt=ändern

=== loesung ===
UPDATE schueler SET klasse='4A' WHERE klasse='3A';

=== test Sichtbare Datenbank | punkte=1 | sichtbar ===

=== test Andere Daten | punkte=2 ===
INSERT INTO schueler VALUES (1,'Eva','3A'), (2,'David','2B');
```

- Se comparan columnas, tipos de datos, NULL, valores predeterminados, AUTO_INCREMENT, claves primarias y externas, UNIQUE y los índices exigidos. El orden de las columnas y los nombres de las claves no cuentan.
- `CHECK`, los disparadores y los procedimientos no se comparan. Una comprobación (`pruefung`) muestra si funcionan.
- Una transacción sin `COMMIT` no cambia nada.

## Comprobaciones

Una comprobación (`pruefung`) tiene sus propios puntos y debe ser correcta en todas las bases de prueba. Se ejecuta aunque falle un comando posterior de la solución entregada. Si hay comprobaciones pero ninguna sección `test`, solo cuentan las comprobaciones. Con `punkte=0`, un test sirve únicamente como base de datos para las comprobaciones.

```
=== pruefung Tabelle kurs | punkte=2 | struktur ===
kurs

=== pruefung Unbekannter Schüler | punkte=1 | fehler ===
INSERT INTO kurs (nr, schueler) VALUES (1, 999);

=== pruefung Anzahl je Klasse | punkte=1 ===
SELECT klasse, COUNT(*) FROM schueler GROUP BY klasse;
```

| Título | Contenido | Se cumple si |
|---|---|---|
| sin añadido | consultas o comandos | se ejecutan sin errores y devuelven lo mismo que después de la solución modelo |
| `fehler` (error) | comando, p. ej. un `INSERT` | falla por el mismo motivo que después de la solución modelo. `fehler=1452,3819` indica los números de error permitidos. |
| `inhalt` (contenido) | nombres de tablas, vacío: todas | el contenido coincide |
| `struktur` (estructura) | nombres de tablas, vacío: todas | la estructura coincide |

Los cambios de un comando de comprobación se descartan, excepto `CREATE`, `ALTER` y `DROP`. Con `sichtbar` se puede ejecutar la comprobación antes de la entrega, siempre que haya también un test visible.

## Reglas sobre el comando

```
=== regel Mit Verbund | punkte=1 ===
muss JOIN
ohne UNTERABFRAGE
```

Cada línea empieza con `muss` (debe contener) u `ohne` (sin); `oder` (o) separa varias posibilidades: `muss EXISTS oder IN`. Se buscan palabras enteras y secuencias como `GROUP BY` o `SELECT *`; los comentarios y las cadenas de texto no cuentan. `UNTERABFRAGE` (subconsulta) representa un `SELECT` entre paréntesis.

**No hay puntos sin trabajo:** las reglas y comprobaciones que ya se cumplen sin solución solo cuentan si hay algo más que sea correcto.

## Diagrama ER

El diagrama se genera a partir de las tablas de la base visible, es decir, de `CREATE TABLE` o de un volcado cargado. Solo hay relaciones donde existe un `FOREIGN KEY`; una relación n:m aparece como tabla intermedia. Las vistas no figuran en el diagrama.

| Símbolo al final de la línea | Significado |
|---|---|
| pata de gallo con círculo | cualquier número, también ninguno |
| raya con círculo | como máximo uno. Junto a la tabla de destino, si la clave externa puede ser `NULL`; junto a la tabla con la clave externa, si esta es única (`UNIQUE`, 1:1). |
| dos rayas | exactamente uno |

Las tablas se ordenan automáticamente. Con **ER-Diagramm** encima de la vista previa se pueden mover; su posición queda entonces en la sección `diagramm`, una tabla por línea: `schueler 0 120`. Las tablas sin línea se añaden debajo. **Automatisch anordnen** (ordenar automáticamente) elimina la sección.

### Editar tablas en el editor ER

**ER-Diagramm** encima de la vista previa y después **Bearbeiten …** (editar) abre el editor con las tablas de la base visible, también las de un volcado. Al hacer clic en una tabla o línea se ven sus propiedades a la derecha.

- **+ Tabelle** (tabla) y **+ Spalte** (columna) añaden elementos. PK = clave primaria, NN = `NOT NULL`, UQ = `UNIQUE`, AI = `AUTO_INCREMENT`. El valor predeterminado es un número, un texto o una función como `CURRENT_TIMESTAMP`.
- **+ Beziehung** (relación) une dos tablas con 1 : n, 1 : 1 o n : m. La columna de la clave externa se crea sola; si ya existe una con el mismo nombre y tipo de datos, se utiliza.
- Para n : m se crea una tabla intermedia al aplicar los cambios. Con **Zwischentabelle jetzt anlegen** (crear ahora la tabla intermedia) puede recibir columnas propias.
- **Weitere Angaben** (otras cláusulas): una cláusula por línea como en `CREATE TABLE`, p. ej. `CHECK (preis > 0)` o `UNIQUE (vorname, nachname)`.
- **Übernehmen** (aplicar) prueba las tablas en MySQL y las escribe como `CREATE TABLE` en la sección `struktur`. `INSERT`, las vistas y los disparadores se conservan; los comentarios dentro de `CREATE TABLE` se pierden. Si el resto del texto ya no encaja con las tablas, aparece un aviso. Ctrl+Z en el texto lo deshace todo.

Las tablas con variables `{x}` o `CREATE TABLE … SELECT` solo se pueden editar en el texto.

### Datos de demostración

**Demodaten …** (datos de demostración) genera de 1 a 200 filas por tabla, como contenido de la base visible o como test oculto con otros valores. Los valores dependen del nombre y del tipo de la columna (`vorname`, `plz`, `preis`, `geburtsdatum` …) y cumplen las claves y las condiciones `CHECK`. Las personas y direcciones son ficticias.

## Preguntas: dibujar un diagrama ER {#zeichnen}

Con `eingabe=diagramm` se dibujan tablas, columnas y relaciones sin escribir SQL. **Muster …** (plantilla) inserta una pregunta completa.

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

| Sección | Contenido |
|---|---|
| `loesung` | tablas de la solución modelo como `CREATE TABLE`, también de un volcado. Nunca son legibles en el navegador del alumnado. |
| `vorlage` | tablas con las que se empieza, opcional. Lo que ya es correcto en ellas no da puntos. |
| `namen` | otros nombres permitidos para tablas y columnas, `*` representa cualquier tabla |
| `hinweis`, `diagramm` | texto debajo del dibujo, posición de las tablas |

Ambos diagramas también se pueden dibujar: **ER-Diagramm** encima de la vista previa y después **Bearbeiten …** para la solución modelo o **Vorlage bearbeiten …** para el diagrama inicial.

### Evaluación

`bewertet` (evaluado) indica las partes con sus puntos; sin número, una parte vale un punto. Las partes no indicadas no cuentan.

| Parte | Predeterminado | Qué se compara |
|---|---|---|
| `tabellen` | 1 | nombres de las tablas |
| `spalten` | 1 | columnas sin las claves externas |
| `schluessel` | 1 | clave primaria de cada tabla |
| `beziehungen` | 1 | qué tablas están unidas |
| `kardinalitaeten` | 1 | 1 : 1, 1 : n con dirección, n : m |
| `pflicht` | 0 | si la relación es opcional (clave externa `NULL`) |
| `typen` | 0 | tipos de datos, con `typen=genau` también la longitud. Los tipos solo se muestran si esta parte cuenta. |

- Cada parte da puntos de forma proporcional: elementos correctos divididos entre los exigidos más los sobrantes.
- En los nombres no cuentan las mayúsculas, las diéresis (`ä` = `ae`) ni los guiones bajos. En la tabla `kunde`, `kunde_id` equivale a `id`.
- No se evalúan la posición de las tablas ni los nombres de las claves externas. También es libre el nombre de una tabla intermedia si su clave primaria consta solo de claves externas.
- Una tabla intermedia sin datos propios y una relación n : m dibujada son equivalentes.
- Si una tabla tiene un nombre incorrecto pero las columnas correctas, solo se pierde el punto del nombre.
- La respuesta indica cuántos elementos faltan, pero ningún nombre de la solución modelo.

**Musterlösung prüfen** señala claves primarias que faltan, tablas sin relación y nombres desconocidos. **Zeichnung prüfen** (comprobar el dibujo) evalúa el diagrama dibujado en la vista previa; así se puede probar qué soluciones se aceptan.

## Ajustes al principio

| Ajuste | Predeterminado | Significado |
|---|---|---|
| `eingabe=diagramm` | sql | Se dibuja un diagrama ER. De los demás ajustes solo se aplican entonces `bewertet` y `typen`. |
| `reihenfolge=ja` | nein | Cuenta el orden de las filas. |
| `spaltennamen=ja` | nein | Los nombres de las columnas deben coincidir, sin distinguir mayúsculas y minúsculas. |
| `spaltenfolge=nein` | ja | Las columnas pueden estar en cualquier orden. |
| `toleranz=0.01` | últimas cifras | Desviación permitida en los números, también en porcentaje: `toleranz=1%` |
| `ausfuehren=nein` | ja | El texto solo se ejecuta después de la entrega. |
| `tests=nein` | ja | El resultado de los tests visibles solo aparece después de la entrega. |
| `diagramm=nein` | ja | No se muestra ningún diagrama ER. |
| `erlaubt=lesen, struktur` | lesen | Comandos permitidos: `lesen` (leer), `aendern` (INSERT, UPDATE, DELETE), `struktur` (CREATE, ALTER, DROP, vistas), `prozeduren` (procedimientos, también disparadores) |
| `bewertet=inhalt` | según la solución modelo | Qué comparan los tests: `abfrage` (consulta), `inhalt` (contenido), `struktur` (estructura), también varios |
| `typen=ähnlich` | genau | Comparación de tipos: `genau` (exacto), `ähnlich` (similar, p. ej. `INT` = `BIGINT`, `VARCHAR(40)` = `VARCHAR(50)`) o `egal` (ignorar) |
| `zeit=2026-03-15 10:00:00` | hora actual | Hora fija para `NOW()` y `CURDATE()` |

`ja` significa sí, `nein` significa no.

## Variables

`{name}` se sustituye en todas partes por el valor de la variable de la pregunta, p. ej. `WHERE preis > {grenze}`.

## Imágenes en el enunciado

- `[PIG Sql1 ""]`: estructura de la base de datos, con `w60` al 60 % del ancho
- `[PIG Sql1 "er"]`: diagrama ER, también `"er ohne-typen"` (sin tipos), `"er ohne-spalten"` (sin columnas) o solo con algunas tablas: `"er schueler klasse"`
- `[PIG Sql1 "inhalt"]`: contenido de las tablas, como máximo 25 filas por tabla
- `[PIG Sql1 "inhalt schueler"]`: solo las tablas indicadas
- `[PIG Sql1 "demo"]`: campo de entrada para probar, sin entrega

En las preguntas en las que se dibuja un diagrama ER, las imágenes solo muestran el diagrama inicial, nunca la solución modelo.

## Límites

Como máximo 1 MB de texto SQL y unos 10 MB por base de datos, 5 segundos por ejecución, 500 filas mostradas y 10 000 evaluadas. Se puede cargar un archivo con **Datei laden** (cargar archivo), también un volcado de `mysqldump`. Con un volcado que contiene tablas y datos, la sección `struktur` queda vacía; otras bases de prueba lo completan entonces con `dazu`.
{% endraw %}
