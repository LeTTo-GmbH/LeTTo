# Chemie – fórmulas, elementos, moléculas y cristales
Chemie muestra fórmulas, ecuaciones químicas, la tabla periódica, modelos atómicos, moléculas, redes cristalinas y pictogramas de peligro. La mayoría también sirve como pregunta con corrección automática.

[Deutsch](../index.md) · [English](../en/index.md) · [Français](../fr/index.md) · **Español**

![Fórmula estructural, molécula 3D, red cristalina y orbital](../molekuele.png)

*Fórmula estructural, molécula 3D, red cristalina y orbital*

![Los alumnos dibujan una molécula, también con el dedo en el móvil](../zeichnen.png)

*Los alumnos dibujan una molécula, también con el dedo en el móvil*

![Diálogo de configuración con plantillas y ajustes adecuados](../dialog.png)

*Diálogo de configuración con plantillas y ajustes adecuados*

{% raw %}
Cada línea contiene un ajuste <code>nombre = valor</code>; varios en una línea se separan con punto y coma. Los comentarios empiezan con <code>//</code>. Las variables de la pregunta se escriben <code>{nombre}</code>; <code>wahl({n}, HCl, H2SO4, HNO3)</code> elige un texto con un número de un conjunto de datos.

```text
molekuel = Ethanol
eingabe = zeichnen
```

<code>[PIG Chemie1 ""]</code> muestra la imagen configurada. Un plugin basta para muchas imágenes: <code>[PIG Chemie1 "H2SO4"]</code> o <code>[PIG Chemie1 "molekuel=Ethanol;3d;w50"]</code> muestra lo indicado. <code>w50</code> es el ancho en porcentaje. En una pregunta, <code>[PIG Chemie1 "loesung"]</code> muestra la solución; úselo solo en la resolución o en los comentarios.

## Fórmulas y ecuaciones

| Ajuste | Significado |
|---|---|
| <code>formel = H2SO4</code> | fórmula, también la solución de <code>eingabe = formel</code>; separe varias escrituras admitidas con <code>&#124;</code> |
| <code>gleichung = 2 H2 + O2 -&gt; 2 H2O</code> | ecuación química |
| <code>ausgleichen = ja</code> | calcula los coeficientes enteros más pequeños |
| <code>zeige = masse</code> | fórmula con masa molar; <code>stellen = 2</code> fija los decimales |
| <code>stellen = 2</code> | decimales de la masa molar |
| <code>text = Schwefelsäure:</code> | texto antes de la fórmula o encima de la imagen |
| <code>groesse = 24</code> | tamaño de letra de la fórmula |

## Cómo escribir fórmulas

| Notación | Significado |
|---|---|
| <code>SO4^2-  Na+  [Cu(NH3)4]^2+</code> | carga al final; también se entienden <code>SO42-</code> y <code>Fe3+</code>, escriba siempre <code>^</code> tras índices de varias cifras |
| <code>CuSO4*5H2O</code> | agua de cristalización |
| <code>^14C  ^{14}_{6}C</code> | número másico y número atómico |
| <code>CH3-CH2-OH  CH2=CH2  CH#CH</code> | enlace simple, doble y triple |
| <code>NaCl(aq)</code> | estado: <code>(s)</code> sólido, <code>(l)</code> líquido, <code>(g)</code> gaseoso, <code>(aq)</code> disuelto en agua |
| <code>-&gt;  &lt;=&gt;  &lt;-&gt;</code> | reacción, equilibrio, resonancia; texto en la flecha: <code>-&gt;[arriba][abajo]</code> |

## Elementos y átomos

| Ajuste | Significado |
|---|---|
| <code>periodensystem = ja</code> | tabla periódica; <code>hauptgruppen</code> muestra solo los ocho grupos principales |
| <code>perioden = 1-4</code> | solo estos periodos |
| <code>faerben = kategorie</code> | colores según <code>kategorie</code> (categoría), <code>block</code> (bloque), <code>en</code> (electronegatividad), <code>zustand</code> (estado a 20 °C) o <code>nein</code> (ninguno) |
| <code>markiere = Na, gruppe 17</code> | marco rojo para elementos; también <code>periode 2</code>, <code>block d</code>, <code>edelgase</code> (gases nobles) |
| <code>verdecke = Na, Cl</code> | signo de interrogación en lugar del símbolo |
| <code>namen = ja</code> | nombres de los elementos; números con <code>ghs</code>, nombre y número de onda con <code>schwingung</code> |
| <code>masse = nein</code> | mostrar u ocultar las masas atómicas |
| <code>legende = nein</code> | sin leyenda |
| <code>atom = ^23Na</code> | modelo de capas; iones con <code>Na+</code>, neutrones solo con número másico |
| <code>konfiguration = Fe</code> | configuración electrónica; <code>darstellung = kaesten</code> (casillas), <code>text</code> o <code>edelgas</code> (gas noble) |
| <code>orbital = 2pz</code> | orbital: <code>1s</code>, <code>2px</code>, <code>2py</code>, <code>2pz</code>, <code>3dxy</code>, <code>3dxz</code>, <code>3dyz</code>, <code>3dx2-y2</code>, <code>3dz2</code>. Se muestra la parte angular; los colores son los signos. |

## Moléculas

| Ajuste | Significado |
|---|---|
| <code>molekuel = Ethanol</code> | nombre alemán o fórmula de una sustancia conocida, o un texto SMILES como <code>CC(=O)O</code>, que indican PubChem o Wikipedia |
| <code>darstellung = skelett</code> | <code>skelett</code> (esqueleto), <code>valenz</code> (todos los átomos), <code>lewis</code> (con pares de electrones) o <code>3d</code> para girar |
| <code>stil = kugelstab</code> | imágenes 3D: <code>kugelstab</code> (bolas y varillas), <code>kalotten</code> (compacto) o <code>staebe</code> (varillas) |
| <code>drehen = ja</code> | las imágenes 3D giran solas |
| <code>nummern = ja</code> | números de los átomos para <code>loesung = atome 2, 3</code> |
| <code>schwingung = H2O</code> | vibración molecular de <code>H2O</code>, <code>CO2</code>, <code>SO2</code>, <code>NH3</code>, <code>HCl</code> o <code>N2</code> |
| <code>mode = 1</code> | número de la vibración |

## Cristales y pictogramas de peligro

| Ajuste | Significado |
|---|---|
| <code>gitter = NaCl</code> | tipo <code>sc</code>, <code>krz</code> (cúbica centrada en el cuerpo), <code>kfz</code> (centrada en las caras), <code>hdp</code> (hexagonal compacta), <code>diamant</code>, <code>graphit</code>, <code>zinkblende</code>, <code>fluorit</code> o una sustancia como <code>NaCl</code>, <code>CsCl</code>, <code>ZnS</code>, <code>CaF2</code>, <code>MgO</code>, <code>Fe</code>, <code>Cu</code>, <code>Mg</code>, <code>Si</code> |
| <code>zellen = 2</code> | de 1 a 3 celdas unidad por dirección |
| <code>ghs = 2, 6</code> | pictogramas: 1 explosivo, 2 inflamable, 3 comburente, 4 gas a presión, 5 corrosivo, 6 tóxico, 7 irritante, 8 peligro para la salud, 9 peligro para el medio ambiente. Dibujos simplificados, no aptos para etiquetar recipientes. |

## Respuesta de los alumnos

| Ajuste | Significado |
|---|---|
| <code>eingabe = formel</code> | escribir una fórmula |
| <code>eingabe = koeffizienten</code> | ajustar una ecuación; la solución se calcula si no hay coeficientes |
| <code>eingabe = gleichung</code> | escribir la ecuación completa |
| <code>eingabe = element</code> | tocar elementos de la tabla periódica, solución p. ej. <code>loesung = gruppe 17</code> |
| <code>eingabe = felder</code> | completar los símbolos ocultos indicados en <code>verdecke</code> |
| <code>eingabe = atom</code> | indicar protones, neutrones y electrones por capa de <code>atom</code> |
| <code>eingabe = konfiguration</code> | colocar electrones en casillas o escribirlos con <code>darstellung = text</code> |
| <code>eingabe = zeichnen</code> | dibujar la molécula; <code>bewertung = struktur</code> (predeterminado), <code>raum</code> con enlaces en cuña o <code>summe</code> |
| <code>eingabe = isomer</code> | dibujar isómeros de la fórmula molecular de <code>formel</code>; <code>anzahl = 2</code> distintos, la molécula de <code>molekuel</code> no cuenta |
| <code>eingabe = markieren</code> | tocar átomos o enlaces. <code>loesung</code>: <code>chiral</code>, <code>hydroxy</code>, <code>carbonyl</code>, <code>carboxy</code>, <code>aldehyd</code>, <code>keto</code>, <code>ester</code>, <code>ether</code>, <code>amino</code>, <code>amid</code>, <code>nitro</code>, <code>halogen</code>, <code>aromat</code>, <code>doppelbindung</code> (doble enlace), <code>polar</code>, un elemento o <code>atome 2, 3</code> |
| <code>eingabe = oxidationszahlen</code> | números de oxidación de <code>formel</code> o <code>molekuel</code> |
| <code>eingabe = elektronenpaare</code> | añadir pares libres y cargas a <code>molekuel</code> |
| <code>eingabe = ghs</code> | tocar los pictogramas adecuados |
| <code>loesung = gruppe 17</code> | solución de <code>eingabe = element</code> y <code>markieren</code> |
| <code>vorgabe = edukte</code> | con <code>eingabe = gleichung</code>: se dan <code>edukte</code> (reactivos) o <code>produkte</code> (productos) |
| <code>oxidation = +1, +7, -2</code> | indicar los números de oxidación si la fórmula no los determina |
| <code>anzahl = 2</code> | número de isómeros |
| <code>elemente = C, H, O</code> | ofrecer solo estos elementos en el área de dibujo |

## Evaluación

| Ajuste | Significado |
|---|---|
| <code>bewertung = summe</code> | fórmulas: cuentan átomos y carga (predeterminado); <code>schreibweise</code>: también orden y paréntesis |
| <code>vielfache = 50%</code> | puntos si la ecuación está ajustada pero no con los números más pequeños: <code>ja</code> (todos, predeterminado), <code>nein</code> (ninguno) o una parte |
| <code>zustand = ja</code> | hay que indicar el estado |
| <code>teilpunkte = nein</code> | solo cuenta una respuesta totalmente correcta; en dibujos, <code>teilpunkte = 40%</code> fija la parte por la fórmula molecular correcta (25 % por defecto) |
| <code>tautomere = ja</code> | se aceptan tautómeros en los dibujos |

## Cálculos

| Llamada | Resultado |
|---|---|
| <code>plugin("Chemie1","M","H2SO4")</code> | masa molar; sin fórmula, la de la configuración. Con unidad: <code>n*1'mol'*plugin("Chemie1","M")</code> |
| <code>plugin("Chemie1","koeffizient","O2")</code> | coeficiente en la ecuación configurada |
| <code>plugin("Chemie1","anteil","H2SO4","O")</code> | fracción másica; <code>anzahl</code> da el número de átomos |
| <code>plugin("Chemie1","Z","Fe")</code> | número atómico; igualmente <code>en</code>, <code>gruppe</code>, <code>periode</code>, <code>valenz</code>, <code>ladung</code> |
| <code>plugin("Chemie1","oxidation","KMnO4","Mn")</code> | número de oxidación |
| <code>plugin("Chemie1","gitter","NaCl","kz")</code> | red: <code>kz</code> número de coordinación, <code>atome</code> por celda, <code>packung</code> empaquetamiento, <code>dichte</code> densidad, <code>kante</code> arista, <code>abstand</code> distancia |

Puntos parciales: la mitad por una fórmula con carga o escritura errónea. Ecuación: mitad por las sustancias, mitad por los coeficientes. En las selecciones cada error anula un acierto.

Las masas atómicas son valores IUPAC abreviados; en elementos sin isótopo estable, el número másico del más duradero. Las formas 3D están calculadas y pueden diferir un poco de las medidas.

{% endraw %}

## Notas
Las formas de las moléculas y la comparación de los dibujos se calculan en el servidor con la biblioteca libre [OpenChemLib](https://github.com/Actelion/openchemlib) (licencia BSD). El navegador no carga nada de otros servidores y la solución permanece en el servidor. Todas las imágenes se pueden imprimir, las preguntas con la respuesta o con espacio para ella. No incluye proteínas, polímeros ni el reconocimiento de nombres sistemáticos.

[Plugins](../../index.md)
