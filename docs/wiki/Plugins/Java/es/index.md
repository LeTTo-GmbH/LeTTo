# Java – escribir, ejecutar y evaluar programas
Con el plugin **Java** los alumnos escriben programas con varios archivos, los ejecutan con entrada y salida directamente en LeTTo y los prueban
antes de la entrega. Se evalúan en el servidor con pruebas de salida, pruebas de métodos, JUnit, reglas y estilo de programación.

[Deutsch](../index.md) · [English](../en/index.md) · [Français](../fr/index.md) · **Español**

![Editor, ejecución y resultado de las pruebas visibles](../testen.png)

Los archivos que escribe un programa se pueden ver después de la ejecución.

![Salida y archivos escritos](../dateien.png)

El diálogo de configuración tiene una pestaña para cada parte del ejercicio.

![Diálogo de configuración con las pruebas](../konfiguration.png)

La impresión de una prueba contiene el código fuente de los alumnos y la evaluación.

## Requisitos en el servidor
El plugin funciona en dos contenedores propios: `letto-plugincode` (imagen `lettohub/letto-service-plugin-code`) recibe los ejercicios,
`letto-plugincode-java` (imagen `lettohub/letto-service-plugin-code-java`) ejecuta los programas y no tiene acceso a la red. El servicio se instala
en el Setup en *Services aktualisieren* → *Service installieren* y no forma parte de los servicios instalados automáticamente. Después de la
primera instalación, reiniciar `letto-question` y `letto-edit` para que se reconozca el nuevo plugin. La memoria se limita con
`PLUGINCODE_MEMORY_LIMIT` (600M) y `PLUGINCODE_JAVA_MEMORY_LIMIT` (2G).

<!-- hilfe -->
{% raw %}
Los alumnos escriben un programa en Java con uno o varios archivos, lo ejecutan directamente en LeTTo y lo entregan. Se evalúa en el servidor con pruebas, reglas y estilo; los puntos de la subpregunta se reparten según los puntos de las pruebas. Sin pruebas, evalúa el docente.

El diálogo de configuración y las palabras clave de un ejercicio están en alemán. Los alumnos ven los botones y los mensajes en su idioma. Esta ayuda utiliza los nombres alemanes y los explica entre paréntesis.

## Uso

- **Ejecutar** (Ctrl+Intro) compila e inicia el programa. Un clic en un mensaje de error lleva a la línea.
- Las entradas se escriben en la línea debajo de la salida. **Terminar entrada** indica al programa que ya no llega nada más.
- Junto a la entrada se indica si los números decimales se escriben con coma o con punto.
- **Probar** ejecuta las pruebas visibles y muestra lo que se esperaba.
- **+** crea un archivo nuevo, por ejemplo `Kreis.java`, `geometrie/Kreis.java` o `werte.txt`.
- Los archivos que escribe el programa aparecen debajo de la salida después de la ejecución.
- **ZIP** descarga todos los archivos, **Restablecer** recupera la plantilla.
- Las líneas con fondo gris y los archivos con candado están dados y no se pueden modificar.

## Estructura del ejercicio

Arriba están los ajustes, después siguen secciones que empiezan con `=== name ===`. En el diálogo de configuración todo se puede introducir mediante las pestañas; la pestaña **Text** muestra el ejercicio completo.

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

### Ajustes

| Ajuste | Significado |
|---|---|
| `zahlen=auto` | formato de los números en la entrada y la salida: `auto` (idioma del alumno), `komma` (coma) o `punkt` (punto) |
| `starten=nein` | el programa no se puede ejecutar antes de la entrega |
| `testen=nein` | las pruebas visibles no se pueden ejecutar antes de la entrega |
| `neu=nein` | los alumnos no pueden crear archivos propios |
| `start=geometrie.Main` | clase de inicio, solo necesaria si varias clases tienen `main` |
| `argumente=3 "a b"` | argumentos predefinidos del programa |

### Secciones

| Sección | Contenido |
|---|---|
| `datei NAME` | archivo para los alumnos; con `gesperrt` solo de lectura, con `unsichtbar` disponible solo para el programa |
| `loesung NAME` | solución modelo de este archivo, nunca legible en el navegador |
| `hinweis` | texto debajo del editor |
| `ausgabe NAME` | prueba con entrada y salida o archivos |
| `methoden NAME` | prueba de métodos individuales |
| `junit KLASSE.java` | clase de prueba propia con JUnit 6 |
| `pruefer KLASSE.java` | programa de comprobación para pruebas de salida |
| `regeln NAME` | elementos del lenguaje, clases y paquetes exigidos o prohibidos |
| `stil NAME` | JavaDoc, nombres y longitud de los métodos |

Los archivos con la extensión `.java` se compilan, todos los demás están en la carpeta de trabajo al iniciar. Los paquetes se crean mediante carpetas: `geometrie/Kreis.java` pertenece al paquete `geometrie`.

Las variables de la pregunta se insertan como `{name}` en los ajustes y la indicación, y como `{{name}}` en los archivos y las pruebas.

### Programas para completar

Si un archivo contiene zonas entre `// <<<` y `// >>>`, los alumnos solo pueden escribir ahí:

```
static boolean istPrim(int n) {
    // <<<
    // >>>
}
```

## Pruebas

Detrás del nombre están los puntos y, si se desea, `versteckt` (oculta). De las pruebas ocultas los alumnos solo ven el nombre, la indicación y el tipo de error. `hinweis=` da un consejo cuando falla una prueba. Los puntos parciales resultan de varias pruebas y, con métodos y JUnit, también dentro de una prueba.

### Prueba de salida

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

Sin `soll` (esperado) vale la salida de la solución modelo. Los números de la entrada y de la salida esperada se escriben con punto; el plugin los adapta al formato de la ejecución. Con `umrechnen=nein` la entrada queda como está.

| Comparación | Significado |
|---|---|
| `text` | palabras y números, los espacios no importan, números con tolerancia (predeterminado) |
| `genau` | cada carácter |
| `zahlen` | solo los números, el texto intermedio no importa |
| `enthaelt` | la salida contiene el valor esperado |
| `regex` | la salida coincide con la expresión regular |
| `programm` | decide un programa de comprobación |

Con `suche` (búsqueda) solo cuentan determinadas partes de la salida. Cada línea es una expresión regular; se comparan sus coincidencias o los grupos entre paréntesis. Todas las expresiones cuentan igual, otras coincidencias no molestan:

```
vergleich=zahlen
suche
> (?i)betrag\D*?(-?\d+[.,]\d+)
> (?i)winkel\D*?(-?\d+[.,]\d+)
```

### Archivos

`datei` coloca para una prueba otro archivo en la carpeta de trabajo, `ergebnis` compara un archivo que el programa debe escribir. Sin líneas vale el archivo de la solución modelo.

```
=== ausgabe Andere Noten | punkte 2 | versteckt ===
datei noten.txt
> 1
> 5
ergebnis statistik.txt
```

### Prueba de métodos

En cada línea hay una llamada y su resultado. Sin resultado vale la solución modelo. Antes de la última expresión puede haber instrucciones:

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

Todos los métodos de prueba cuentan igual. Los alumnos ven el nombre de `@DisplayName`.

### Programa de comprobación

Un programa de comprobación juzga salidas que cambian cada vez, por ejemplo números aleatorios. Cada llamada de `punkte` es un criterio, su texto aparece en los comentarios de la evaluación.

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

| Método | Resultado |
|---|---|
| `ausgabe()`, `zeilen()`, `zahlen()` | salida del programa como texto, líneas o números |
| `eingabe()`, `argumente()` | entrada y argumentos de la prueba |
| `hatDatei(name)`, `datei(name)` | archivos después de la ejecución |
| `rueckgabewert()` | código de retorno del programa, normalmente 0 |
| `punkte(1, cumplido, text)` | criterio con todos los puntos o ninguno |
| `punkte(3, 1.5, text)` | criterio con puntos parciales |

## Reglas

```
=== regeln Rekursion statt Schleife | punkte 1 ===
verboten=java.util.stream, Arrays.sort
> rekursion >= 1
> schleife = 0
```

`verboten` (prohibido) enumera paquetes, clases y métodos. `erlaubt` (permitido) prohíbe todo lo demás excepto `java.lang`. Si se incumple, el programa no se ejecuta y la entrega recibe 0 puntos. Con `pflicht` (obligatorio) en lugar de puntos, esto vale también para las líneas con elementos del lenguaje.

| Elemento del lenguaje | Significado |
|---|---|
| `for`, `foreach`, `while`, `do`, `schleife` | tipos de bucles por separado o todos juntos |
| `if`, `switch`, `bedingt` | bifurcaciones, `bedingt` es el operador `?:` |
| `break`, `continue`, `try`, `throw`, `lambda`, `feld`, `rekursion` | como indica el nombre, `feld` es la creación de un array, `rekursion` la recursividad |
| `vererbung`, `implementiert`, `abstrakt` | clases con `extends`, `implements`, `abstract` |
| `methode`, `konstruktor`, `klasse`, `interface`, `enum`, `record` | número de declaraciones, si se desea con nombre: `methode ggt = 1` |
| `aufruf NAME` | llamadas a un método, por ejemplo `aufruf Math.sqrt = 0` |
| `wort NAME` | palabra clave o nombre en el código fuente, sin comentarios ni cadenas |

## Estilo

| Ajuste | Significado |
|---|---|
| `javadoc=` | `klassen`, `konstruktoren`, `methoden`, `parameter`, `rueckgabe` (retorno), `felder` (atributos), `ausnahmen` (excepciones) o `ja`, `nein` |
| `main=ja`, `privat=ja` | también `main` y las partes privadas necesitan un comentario |
| `woerter=2` | número mínimo de palabras de una descripción, con 0 basta el nombre |
| `namen=` | `klassen`, `methoden`, `variablen`, `konstanten`, `pakete` o `ja`, `nein` |
| `formelzeichen=ja` | se permiten nombres de variables cortos como U o R1 |
| `erlaubt=X_neu` | nombres que se permiten de todos modos |
| `zeilen=40`, `ebenen=4`, `unbenutzt=ja` | longitud y anidamiento máximos de un método, variables sin usar |

Solo se comprueba lo que los alumnos pueden modificar. Las reglas y el estilo solo cuentan si al menos una parte de las pruebas tiene éxito.

## Comprobar el ejercicio

**Aufgabe prüfen** (comprobar ejercicio) en la pestaña **Prüfen** evalúa la solución modelo y la plantilla sin cambios con todas las pruebas. La solución modelo debería obtener todos los puntos, la plantilla ninguno. Entregar la plantilla sin cambios siempre da 0 puntos.

## Comparar entregas

En los resultados de un test, hacer clic en el encabezado de la pregunta y elegir **Comparar las entregas de los alumnos**. Los pares más parecidos aparecen arriba, las partes iguales tienen el mismo color en los dos programas.

- Se compara la estructura de los programas. Otros nombres, otro formato, comentarios u otro orden de los métodos no cambian nada, y el código dado no cuenta.
- El resultado es solo una indicación y no cambia ningún punto. En ejercicios pequeños, las soluciones correctas suelen parecerse de por sí; esos pares llevan la nota **poco código**. La **similitud habitual** de todos los pares ayuda a valorar los resultados.
- Las entregas vacías, sin cambios o ilegibles no se comparan, ni tampoco varios intentos de la misma persona entre sí.
- Solo se comparan las entregas de este test. El plugin no recibe nombres y no guarda nada.

## Ejercicios del plugin SourceCode {#sourcecode}

En el plugin de la pregunta, cambiar el tipo de `SourceCode` a `Java` y abrir el diálogo de configuración: se toman la solución modelo, las pruebas, las palabras clave, las clases permitidas y los puntos; después de guardar, el ejercicio está en el formato nuevo. El nombre del plugin no cambia y el texto de la pregunta tampoco. En la pestaña **Aufgabe** se consigue lo mismo con un texto pegado mediante **Aus dem Plugin SourceCode**.

La pestaña **Prüfen** muestra lo que no se ha tomado. Después, elegir allí **Aufgabe prüfen**, porque el plugin nuevo es más estricto: los programas incorrectos ya no reciben puntos solo por el estilo.

## Código fuente en el enunciado

`[PIG name ""]` muestra todos los archivos visibles, `[PIG name "Main.java"]` solo uno de ellos, con `w60` al 60 % del ancho. `[PIG name "demo"]` es un programa para probar sin entrega.

## Límites

- Un programa no tiene acceso a la red y solo puede usar su propia carpeta de trabajo.
- En la evaluación se permiten 5 segundos de tiempo de cálculo y 64 MB de memoria; ejecutado con entrada, un programa funciona como máximo dos minutos.
- Las ventanas (Swing, JavaFX) no son posibles.
- Un ejercicio tiene como máximo 40 archivos, 60 pruebas y 200 llamadas a métodos.
{% endraw %}
