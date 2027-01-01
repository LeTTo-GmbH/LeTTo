# Musik – escribir, escuchar y evaluar música
Con el plugin **Musik** LeTTo dibuja partituras y las reproduce. Los alumnos escriben notas de oído o según las indicaciones, nombran acordes, intervalos y tonalidades, completan cifrados y encuentran notas falsas. El servidor evalúa con puntos parciales.

[Deutsch](../index.md) · [English](../en/index.md) · [Français](../fr/index.md) · **Español**

véase también: [Plugins](../../index.md)

![Dictado melódico: reproducir, escribir notas, comprobar las propias notas](../diktat.png)

En el diálogo de configuración las notas están a la izquierda como texto y la vista previa en el centro. Las plantillas y los ajustes están en la barra superior, **Importar …** lee MusicXML y MIDI.

![Diálogo de configuración](../konfiguration.png)

## Protección de datos y de la solución
Las notas de un dictado están cifradas en la dirección del archivo de sonido; el servidor crea el sonido al reproducirlo. No se guarda nada ni se usa ningún servicio externo. Los archivos importados solo se leen en el navegador.

## Estructura de la configuración

<!-- erzeugt aus der Hilfe des Plugins, nicht hier aendern -->
{% raw %}
<pre>titel = Canci&oacute;n
tonart = G-Dur
takt = 3/4
noten = "G" G2 B | "C" c2 A | "D7" F2 A | "G" G3 |]
text = Can-ci&oacute;n con a-cor-des ya</pre>
<p>Cada l&iacute;nea (o parte separada por <code>;</code>) es un ajuste. Las l&iacute;neas sin <code>=</code> despu&eacute;s de <code>noten</code> o <code>text</code> los contin&uacute;an. Los comentarios empiezan con <code>//</code> al principio de la l&iacute;nea o tras un espacio. Las variables de la pregunta se insertan con <code>{nombre}</code>, p. ej. <code>tonart = {t}-Dur</code>.</p>
<h2>Notas</h2>
<table border="1" cellpadding="3" style="border-collapse:collapse">
<tr><th>Escritura</th><th>Significado</th></tr>
<tr><td><code>C D E F G A B</code></td><td>do4 a si4; en lugar de <code>B</code> tambi&eacute;n vale <code>H</code></td></tr>
<tr><td><code>c d e</code>, <code>c'</code></td><td>do5, re5, mi5 y do6</td></tr>
<tr><td><code>C,</code> <code>C,,</code></td><td>do3, do2</td></tr>
<tr><td><code>^F</code> <code>_B</code> <code>=F</code></td><td>sostenido, bemol, becuadro (doble <code>^^</code>, <code>__</code>)</td></tr>
<tr><td><code>C2</code> <code>C/</code> <code>C//</code> <code>C3/2</code></td><td>doble, mitad, cuarta parte de la duraci&oacute;n, con puntillo (respecto a <code>laenge</code>, por defecto 1/4)</td></tr>
<tr><td><code>C&gt;D</code> <code>C&lt;D</code></td><td>ritmo con puntillo largo&ndash;corto, corto&ndash;largo</td></tr>
<tr><td><code>z</code> <code>z2</code> <code>Z</code></td><td>silencio, silencio doble, silencio de comp&aacute;s; <code>x</code> es invisible</td></tr>
<tr><td><code>[CEG]2</code></td><td>acorde</td></tr>
<tr><td><code>(3CDE</code></td><td>tresillo (tambi&eacute;n <code>(5</code>, <code>(3:2:4</code>)</td></tr>
<tr><td><code>C-C</code></td><td>ligadura de prolongaci&oacute;n</td></tr>
<tr><td><code>(C D E)</code></td><td>ligadura de expresi&oacute;n</td></tr>
<tr><td><code>|</code> <code>||</code> <code>|]</code></td><td>barra de comp&aacute;s, doble barra, barra final (se a&ntilde;ade al final si no hay barra)</td></tr>
<tr><td><code>|:</code> <code>:|</code> <code>|1</code> <code>:|2</code></td><td>repetici&oacute;n, primera y segunda vez</td></tr>
<tr><td><code>"Am7"</code></td><td>cifrado antes de la nota</td></tr>
<tr><td><code>"^dolce"</code> <code>"_rit."</code></td><td>texto encima o debajo del pentagrama</td></tr>
</table>
<p><b>Atenci&oacute;n:</b> en las notas, <code>B</code> y <code>H</code> son ambos el si. El si bemol se escribe <code>_B</code> (o resulta de la tonalidad). Las alteraciones de la tonalidad no se repiten: en sol mayor <code>F</code> es un fa sostenido. Una alteraci&oacute;n vale hasta el final del comp&aacute;s.</p>
<h3>Signos antes de la nota</h3>
<p><code>.C</code> staccato, <code>!staccatissimo!</code>, <code>!tenuto!</code>, <code>!&gt;!</code> acento, <code>!^!</code> marcato, <code>!fermata!</code> calder&oacute;n, <code>!upbow!</code> arco arriba, <code>!downbow!</code> arco abajo, <code>!+!</code> pizzicato de la mano izquierda, <code>!trill!</code> trino, <code>!mordent!</code>, <code>!pralltriller!</code>, <code>!turn!</code> grupeto.</p>
<p>Din&aacute;mica: <code>!pp! !p! !mp! !mf! !f! !ff! !sfz! !fp!</code>. Crescendo <code>!&lt;(! C D E !&lt;)! F</code>, decrescendo <code>!&gt;(! C D E !&gt;)! F</code>; el final se pone antes de la &uacute;ltima nota.</p>
<h3>Cifrado de acordes</h3>
<p>Son habituales <code>C</code>, <code>Am</code>, <code>G7</code>, <code>Cmaj7</code>, <code>Dsus4</code>, <code>F#m7b5</code>, <code>C/E</code>, <code>N.C.</code> Con <code>namen = deutsch</code> (por defecto) las notas se llaman H (si) y B (si bemol), con <code>namen = englisch</code> B y B&#9837;, al escribir y al mostrar. <code>Bb</code> es siempre el si bemol.</p>
<h2>Letra</h2>
<p><code>text = Cam-pa-ne-ro</code> : cada s&iacute;laba se coloca bajo una nota. <code>-</code> separa s&iacute;labas, <code>_</code> mantiene la s&iacute;laba una nota m&aacute;s, <code>*</code> omite una nota, <code>~</code> une palabras en una nota. M&aacute;s estrofas: <code>text2</code>, <code>text3</code>.</p>
<h2>Escalas, acordes e intervalos</h2>
<p>En lugar de <code>noten</code>, estos comandos crean las notas con las alteraciones correctas, por defecto en redondas sin comp&aacute;s (con <code>laenge = 1/4</code> y <code>takt = 4/4</code> como negras en compases). Varios valores se separan con comas.</p>
<table border="1" cellpadding="3" style="border-collapse:collapse">
<tr><th>Ajuste</th><th>Significado</th></tr>
<tr><td><code>tonleiter = G-Dur</code></td><td>escala (<code>Dur</code> = mayor, <code>Moll</code> = menor); tambi&eacute;n <code>a-Moll harmonisch</code>, <code>a-Moll melodisch</code>, <code>D dorisch</code>, <code>C-Dur pentatonisch</code>, <code>C chromatisch</code></td></tr>
<tr><td><code>akkord = C, Am, G7</code></td><td>tr&iacute;adas (mayor, <code>m</code>, <code>dim</code>, <code>aug</code>, <code>sus4</code>) y cuatr&iacute;adas (<code>7</code>, <code>maj7</code>, <code>m7</code>, <code>dim7</code>, <code>m7b5</code>, <code>6</code> &hellip;)</td></tr>
<tr><td><code>umkehrung = 1</code></td><td>inversi&oacute;n: 0 estado fundamental, 1, 2, 3; o el bajo en el nombre: <code>akkord = C/E</code></td></tr>
<tr><td><code>intervall = c1 g3</code></td><td>intervalo desde do4: <code>g3</code> tercera mayor, <code>k3</code> menor, <code>r5</code> quinta justa, <code>&uuml;4</code> cuarta aumentada, <code>v5</code> quinta disminuida, descendente con <code>ab</code></td></tr>
<tr><td><code>richtung = auf | ab | aufab</code></td><td>direcci&oacute;n de la escala y del intervalo: ascendente, descendente, ambas</td></tr>
<tr><td><code>klang = zusammen | nacheinander</code></td><td>notas juntas o una tras otra</td></tr>
<tr><td><code>vorzeichnung = ja</code></td><td>alteraciones de la escala en la armadura en lugar de junto a las notas</td></tr>
</table>
<p>Con conjuntos de datos: <code>tonleiter = wahl({n}, C-Dur, G-Dur, D-Dur)</code> toma la primera entrada para n = 1, la segunda para n = 2, etc.</p>
<h2>Preguntas con respuesta</h2>
<p>Indique el plugin como respuesta de la subpregunta (p. ej. <code>Musik1</code>). La soluci&oacute;n est&aacute; en la configuraci&oacute;n; los alumnos no la ven, tampoco en el c&oacute;digo fuente de la p&aacute;gina. Para la soluci&oacute;n o los comentarios, <code>[PIG Musik1 "loesung"]</code> muestra la partitura completa.</p>
<table border="1" cellpadding="3" style="border-collapse:collapse">
<tr><th>Ajuste</th><th>Significado</th></tr>
<tr><td><code>eingabe = noten</code></td><td>escribir notas; con varias voces <code>eingabe(links) = noten</code></td></tr>
<tr><td><code>eingabe = rhythmus</code></td><td>escribir solo duraciones y silencios, todas las notas est&aacute;n en la l&iacute;nea central</td></tr>
<tr><td><code>eingabe = name</code></td><td>nombrar los acordes, intervalos, escalas o notas (varios separados por comas)</td></tr>
<tr><td><code>eingabe = tonart</code></td><td>nombrar la tonalidad de la partitura</td></tr>
<tr><td><code>eingabe = akkorde</code></td><td>completar los cifrados que faltan</td></tr>
<tr><td><code>eingabe = fehler</code></td><td>encontrar notas equivocadas a prop&oacute;sito toc&aacute;ndolas</td></tr>
<tr><td><code>vorgabe = 1</code></td><td>n&uacute;mero de notas dadas (con <code>akkorde</code>: de cifrados)</td></tr>
<tr><td><code>bewertung = &hellip;</code></td><td>lo que cuenta: <code>tonhoehe</code> (altura), <code>oktave</code> (octava), <code>vorzeichen</code> (alteraciones), <code>notenwert</code> (duraci&oacute;n). Por defecto en <code>noten</code>: todo, en los comandos cortos: altura y alteraciones</td></tr>
<tr><td><code>auswahl = G, C, D7</code></td><td>con <code>akkorde</code>: lista de selecci&oacute;n en lugar de un campo</td></tr>
<tr><td><code>fehler = 3, 6</code></td><td>cambia la 3.&ordf; y la 6.&ordf; nota por otras falsas</td></tr>
<tr><td><code>teilpunkte = nein</code></td><td>solo cuenta la respuesta totalmente correcta; si no, hay puntos por nota</td></tr>
</table>
<ul>
<li>Sin <code>notenwert</code> las duraciones y el n&uacute;mero de notas est&aacute;n dados; con <code>notenwert</code> el alumno ve compases vac&iacute;os. Todav&iacute;a no se pueden escribir tresillos.</li>
<li>Sin <code>oktave</code> toda la respuesta puede estar desplazada por octavas (no si hay notas dadas). Sin <code>vorzeichen</code>, fa sostenido = sol bemol.</li>
<li>Las notas olvidadas cuentan como ausentes, las siguientes siguen siendo correctas. Cada nota de m&aacute;s anula una nota. La altura correcta con duraci&oacute;n incorrecta da media nota.</li>
<li>Los nombres de acordes valen en todas las formas habituales: <code>Am</code>, <code>a</code>, <code>a-Moll</code>, <code>Amin</code>. La inversi&oacute;n solo cuenta si se indica, o siempre con <code>bewertung = umkehrung</code>.</li>
</ul>
<p><b>Acordes que faltan:</b> ponga un signo de interrogaci&oacute;n ante los acordes buscados: <code>"G" G2 B | "?D7" A2 F</code>. Otras respuestas correctas se separan con una barra vertical: <code>"?D7|D"</code>. Sin signos de interrogaci&oacute;n se buscan todos los cifrados despu&eacute;s de los primeros <code>vorgabe</code>. Si falta el bajo de <code>"?G/H"</code> o es incorrecto, se concede la mitad; <code>"?G/H|G"</code> acepta ambos.</p>
<p><b>Notas falsas:</b> <code>noten</code> contiene la versi&oacute;n falsa, precedida de la nota correcta: <code>C D !statt ^F!F G</code>, en acordes <code>!statt [CEG]![CFG]</code>. O escriba las notas correctas (o un comando corto) y <code>fehler = 3, 6</code> cambia la 3.&ordf; y la 6.&ordf;; la nota falsa la elige el plugin o usted: <code>fehler = 3: _B</code>. Los silencios no cuentan. Con varias voces: <code>fehler(links) = 2</code>. Cada nota marcada por error anula una encontrada. La soluci&oacute;n muestra la versi&oacute;n correcta con un c&iacute;rculo alrededor de las notas corregidas.</p>
<p><b>Escribir notas:</b> elija duraci&oacute;n y alteraci&oacute;n en la barra y toque en el pentagrama, o use el teclado de piano. Tocar una nota la selecciona, arrastrarla o &#9650;&#9660; la desplaza, tocar entre dos notas inserta otra. Con el teclado: nombres de las notas, flechas, <code>#</code>, Supr, <code>1</code>&ndash;<code>5</code> de redonda a semicorchea, Ctrl+Z.</p>
<h2>Sonido: reproducci&oacute;n y dictado</h2>
<table border="1" cellpadding="3" style="border-collapse:collapse">
<tr><th>Ajuste</th><th>Significado</th></tr>
<tr><td><code>ton = ja</code></td><td>bot&oacute;n para reproducir la partitura. En una pregunta suena la versi&oacute;n correcta: as&iacute; se crea un dictado.</td></tr>
<tr><td><code>ton = eingabe</code></td><td>el alumno puede escuchar sus propias notas; <code>ton = beides</code> para ambas cosas</td></tr>
<tr><td><code>notenbild = nein</code></td><td>solo escuchar, sin mostrar notas (educaci&oacute;n auditiva), sin respuesta o con <code>eingabe = name</code> o <code>tonart</code></td></tr>
<tr><td><code>tempo = 1/4=80</code></td><td>tempo, tambi&eacute;n <code>Andante</code>, <code>Allegro</code> &hellip;; por defecto 96 negras por minuto</td></tr>
<tr><td><code>vorzaehler = 1</code></td><td>n&uacute;mero de compases de clic antes del comienzo; 1 por defecto en dictados con duraciones, <code>0</code> los desactiva</td></tr>
<tr><td><code>anhoeren = 3</code></td><td>cu&aacute;ntas veces debe escucharlo el alumno. Es un recordatorio, no un l&iacute;mite seguro: al iniciar sesi&oacute;n de nuevo el contador vuelve a cero.</td></tr>
<tr><td><code>instrument = klavier</code></td><td><code>klavier</code> (piano), <code>orgel</code> (&oacute;rgano), <code>floete</code> (flauta), <code>streicher</code> (cuerdas), <code>blech</code> (metales), <code>gitarre</code> (guitarra), <code>klick</code>; por voz <code>instrument(vc) = streicher</code></td></tr>
<tr><td><code>begleitung = nein</code></td><td>no tocar los cifrados; <code>begleitung = gitarre</code> elige su sonido</td></tr>
</table>
<pre>tonart = G-Dur
takt = 3/4
tempo = 1/4=80
noten = G2 A | B2 A | G3 |]
vorgabe = 1
ton = ja
eingabe = noten</pre>
<p>Con <code>vorgabe = 1</code> se da la primera nota y el alumno conoce el sonido inicial. Se oyen repeticiones, ligaduras, staccato, din&aacute;mica y crescendo. Los sonidos se calculan y son sencillos a prop&oacute;sito. Un ejemplo dura como m&aacute;ximo 120 segundos; <code>ausschnitt</code> lo acorta.</p>
<h2>Varias voces</h2>
<table border="1" cellpadding="3" style="border-collapse:collapse">
<tr><th>Ajuste</th><th>Significado</th></tr>
<tr><td><code>system = klavier</code></td><td>piano: <code>noten(rechts) = &hellip;</code> (mano derecha), <code>noten(links) = &hellip;</code> (mano izquierda)</td></tr>
<tr><td><code>system = chor</code></td><td>coro en cuatro pentagramas: <code>sopran</code>, <code>alt</code>, <code>tenor</code>, <code>bass</code> (abreviado <code>s a t b</code>), letra con <code>text(sopran) = &hellip;</code></td></tr>
<tr><td><code>system = chor2</code></td><td>las mismas voces en dos pentagramas</td></tr>
<tr><td><code>system = streicher</code></td><td>cuerdas: <code>vl1</code>, <code>vl2</code>, <code>va</code>, <code>vc</code>, <code>kb</code></td></tr>
<tr><td><code>system = orchester</code></td><td>orquesta: <code>fl</code>, <code>ob</code>, <code>kl</code>, <code>fg</code>, <code>hr</code>, <code>trp</code>, <code>pos</code>, <code>tb</code>, <code>pk</code>, <code>vl1</code>, <code>vl2</code>, <code>va</code>, <code>vc</code>, <code>kb</code>; las voces sin notas se omiten, tambi&eacute;n con <code>streicher</code>. Los nombres se cambian con <code>name(kl) = Clarinete</code></td></tr>
<tr><td><code>noten(fl) = &hellip;</code></td><td>su propia formaci&oacute;n con nombres libres</td></tr>
<tr><td><code>name(fl) = Flauta</code></td><td>nombre delante del pentagrama</td></tr>
<tr><td><code>transponiert(kl) = B</code></td><td>instrumento transpositor: <code>B</code> (si bemol), <code>A</code> (la), <code>Es</code> (mi bemol), <code>F</code> (fa), <code>G</code> (sol), <code>D</code> (re); con <code>,</code> una octava m&aacute;s grave (clarinete bajo <code>B,</code>), <code>C,</code> solo una octava m&aacute;s grave. Escriba las notas como las lee el m&uacute;sico; <code>tonart</code> es la tonalidad real y de ella resulta la armadura de la voz.</td></tr>
<tr><td><code>schluessel(vc) = bass</code></td><td>clave: <code>violin</code> (sol), <code>violin8</code> (sol, octava baja), <code>bass</code> (fa), <code>alt</code>, <code>tenor</code> (do)</td></tr>
<tr><td><code>klammer(fl,ob) = gerade</code></td><td><code>akkolade</code> (llave), <code>gerade</code> o <code>chor</code> (corchete) de la primera a la segunda voz</td></tr>
<tr><td><code>zeile(alt) = sopran</code></td><td>dos voces en un pentagrama</td></tr>
<tr><td><code>hals(alt) = ab</code></td><td>plicas hacia arriba (<code>auf</code>) o hacia abajo (<code>ab</code>)</td></tr>
<tr><td><code>oktave(links) = -1</code></td><td>leer las notas una octava m&aacute;s grave</td></tr>
</table>
<h2>Importar de MuseScore y otros programas</h2>
<p>El bot&oacute;n &laquo;Importar &hellip;&raquo; del di&aacute;logo de configuraci&oacute;n lee MusicXML (<code>.musicxml</code>, <code>.xml</code>, <code>.mxl</code>) y MIDI (<code>.mid</code>). En MuseScore: Archivo &gt; Exportar &gt; MusicXML. Despu&eacute;s se eligen voces y compases; el resultado se escribe como texto en la configuraci&oacute;n y puede cambiarse all&iacute;. El archivo solo se lee en el navegador.</p>
<ul>
<li>MusicXML transfiere notas, tresillos, ligaduras, articulaciones, din&aacute;mica, cifrados, letra, repeticiones e instrumentos transpositores. Faltan las notas de adorno, la percusi&oacute;n y los cambios de clave, tonalidad o comp&aacute;s; el di&aacute;logo lo indica.</li>
<li>MIDI no contiene notaci&oacute;n. Las duraciones y las alteraciones se estiman y deben revisarse. MusicXML siempre es mejor.</li>
<li><b>Derechos de autor:</b> importar obras protegidas tambi&eacute;n es una reproducci&oacute;n. Son libres las obras cuyos autores murieron hace m&aacute;s de 70 a&ntilde;os; una edici&oacute;n o un arreglo moderno puede seguir protegido.</li>
</ul>
<h2>Ajustes</h2>
<table border="1" cellpadding="3" style="border-collapse:collapse">
<tr><th>Ajuste</th><th>Significado</th></tr>
<tr><td><code>tonart = G-Dur</code></td><td>tonalidad; tambi&eacute;n <code>e-Moll</code>, <code>B-Dur</code>, <code>F#m</code>, <code>D dorisch</code> &hellip;</td></tr>
<tr><td><code>takt = 3/4</code></td><td>comp&aacute;s 4/4, 6/8 &hellip;, <code>C</code>, <code>C|</code>, <code>frei</code> (libre)</td></tr>
<tr><td><code>laenge = 1/4</code></td><td>duraci&oacute;n de una nota sin n&uacute;mero, por defecto 1/4</td></tr>
<tr><td><code>titel = Canci&oacute;n</code></td><td>t&iacute;tulo; <code>komponist = &hellip;</code> va a la derecha</td></tr>
<tr><td><code>takte = 4</code></td><td>como m&aacute;ximo tantos compases por l&iacute;nea</td></tr>
<tr><td><code>breite = 900</code></td><td>anchura de la hoja; valores menores dan notas m&aacute;s grandes</td></tr>
<tr><td><code>taktnummern = ja</code></td><td>n&uacute;mero de comp&aacute;s al principio de la l&iacute;nea (una anacrusa es el comp&aacute;s 0)</td></tr>
<tr><td><code>ausschnitt = 3-6</code></td><td>mostrar solo estos compases</td></tr>
<tr><td><code>namen = englisch</code></td><td>escritura de los cifrados: <code>deutsch</code> o <code>englisch</code></td></tr>
</table>
<h2>Imagen en la pregunta</h2>
<p><code>[PIG Musik1 ""]</code>, con media anchura <code>[PIG Musik1 "w50"]</code>, fragmento <code>[PIG Musik1 "ausschnitt=1-4"]</code>. El porcentaje se refiere a toda la hoja para que las notas tengan el mismo tama&ntilde;o en todas las im&aacute;genes; las piezas cortas se agrandan p. ej. con <code>breite = 450</code>. Cada ajuste puede cambiarse en la imagen, varios separados por <code>;</code>. En pantallas estrechas la partitura se vuelve a componer. Para escuchar, el plugin debe insertarse como subpregunta o con la etiqueta PIT; una imagen no tiene sonido.</p>
<p>Los compases de longitud incorrecta se indican debajo de la vista previa en el di&aacute;logo de configuraci&oacute;n.</p>
<p><small>Composici&oacute;n: VexFlow (licencia MIT), fuente musical Bravura (SIL Open Font License).</small></p>
{% endraw %}
