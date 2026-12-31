# Java – écrire, exécuter et évaluer des programmes
Avec le plugin **Java**, les élèves écrivent des programmes de plusieurs fichiers, les exécutent avec entrée et sortie directement dans LeTTo
et les testent avant la remise. L'évaluation se fait sur le serveur : tests de sortie, tests de méthodes, JUnit, règles et style de programmation.

[Deutsch](../index.md) · [English](../en/index.md) · **Français** · [Español](../es/index.md)

![Éditeur, exécution et résultat des tests visibles](../testen.png)

Les fichiers écrits par un programme peuvent être consultés après l'exécution.

![Sortie et fichiers écrits](../dateien.png)

La boîte de configuration contient un onglet pour chaque partie de l'exercice.

![Boîte de configuration avec les tests](../konfiguration.png)

L'impression d'un test contient le code source des élèves et l'évaluation.

## Conditions sur le serveur
Le plugin fonctionne dans deux conteneurs séparés : `letto-plugincode` (image `lettohub/letto-service-plugin-code`) reçoit les exercices,
`letto-plugincode-java` (image `lettohub/letto-service-plugin-code-java`) exécute les programmes et n'a pas accès au réseau. Le service s'installe
dans le Setup sous *Services aktualisieren* → *Service installieren* ; il ne fait pas partie des services installés automatiquement. Après la
première installation, redémarrer `letto-question` et `letto-edit` pour que le nouveau plugin soit reconnu. La mémoire est limitée par
`PLUGINCODE_MEMORY_LIMIT` (600M) et `PLUGINCODE_JAVA_MEMORY_LIMIT` (2G).

<!-- hilfe -->
{% raw %}
Les élèves écrivent un programme Java composé d'un ou de plusieurs fichiers, l'exécutent directement dans LeTTo et le remettent. L'évaluation se fait sur le serveur avec des tests, des règles et le style ; les points de la sous-question sont répartis selon les points des tests. Sans tests, c'est l'enseignant qui évalue.

La boîte de configuration et les mots-clés d'un exercice sont en allemand. Les élèves voient les boutons et les messages dans leur langue. Cette aide utilise les noms allemands et les explique entre parenthèses.

## Utilisation

- **Exécuter** (Ctrl+Entrée) compile et lance le programme. Un clic sur un message d'erreur mène à la ligne concernée.
- Les entrées se tapent dans la ligne sous la sortie. **Terminer l'entrée** indique au programme que plus rien ne suivra.
- À côté de la saisie est indiqué si les nombres décimaux s'écrivent avec une virgule ou un point.
- **Tester** lance les tests visibles et montre ce qui était attendu.
- **+** crée un nouveau fichier, par exemple `Kreis.java`, `geometrie/Kreis.java` ou `werte.txt`.
- Les fichiers écrits par le programme apparaissent sous la sortie après l'exécution.
- **ZIP** télécharge tous les fichiers, **Réinitialiser** rétablit le modèle.
- Les lignes sur fond gris et les fichiers avec un cadenas sont imposés et ne peuvent pas être modifiés.

## Structure de l'exercice

Les réglages se trouvent en haut, suivis de sections commençant par `=== name ===`. Dans la boîte de configuration, tout peut être saisi à l'aide des onglets ; l'onglet **Text** montre l'exercice complet.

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

### Réglages

| Réglage | Signification |
|---|---|
| `zahlen=auto` | format des nombres en entrée et en sortie : `auto` (langue de l'élève), `komma` (virgule) ou `punkt` (point) |
| `starten=nein` | programme non exécutable avant la remise |
| `testen=nein` | tests visibles non exécutables avant la remise |
| `neu=nein` | les élèves ne peuvent pas créer leurs propres fichiers |
| `start=geometrie.Main` | classe de départ, nécessaire seulement si plusieurs classes ont un `main` |
| `argumente=3 "a b"` | arguments du programme par défaut |

### Sections

| Section | Contenu |
|---|---|
| `datei NAME` | fichier pour les élèves ; avec `gesperrt` en lecture seule, avec `unsichtbar` disponible uniquement pour le programme |
| `loesung NAME` | solution modèle de ce fichier, jamais lisible dans le navigateur |
| `hinweis` | texte sous l'éditeur |
| `ausgabe NAME` | test avec entrée et sortie ou fichiers |
| `methoden NAME` | test de méthodes individuelles |
| `junit KLASSE.java` | classe de test personnelle avec JUnit 6 |
| `pruefer KLASSE.java` | programme de contrôle pour les tests de sortie |
| `regeln NAME` | éléments du langage, classes et paquets exigés ou interdits |
| `stil NAME` | JavaDoc, noms et longueur des méthodes |

Les fichiers se terminant par `.java` sont compilés, tous les autres se trouvent dans le dossier de travail au démarrage. Les paquets sont créés par des dossiers : `geometrie/Kreis.java` appartient au paquet `geometrie`.

Les variables de la question s'insèrent sous la forme `{name}` dans les réglages et l'indication, et `{{name}}` dans les fichiers et les tests.

### Programmes à compléter

Si un fichier contient des zones entre `// <<<` et `// >>>`, les élèves ne peuvent écrire que là :

```
static boolean istPrim(int n) {
    // <<<
    // >>>
}
```

## Tests

Le nom est suivi des points et, si souhaité, de `versteckt` (caché). Pour les tests cachés, les élèves ne voient que le nom, l'indication et le type d'erreur. `hinweis=` donne un conseil lorsqu'un test échoue. Les points partiels proviennent de plusieurs tests et, pour les méthodes et JUnit, également de l'intérieur d'un test.

### Test de sortie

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

Sans `soll` (attendu), c'est la sortie de la solution modèle qui compte. Les nombres de l'entrée et de la sortie attendue s'écrivent avec un point ; le plugin les adapte au format de l'exécution. Avec `umrechnen=nein`, l'entrée reste telle quelle.

| Comparaison | Signification |
|---|---|
| `text` | mots et nombres, les espaces sont ignorés, nombres avec tolérance (par défaut) |
| `genau` | chaque caractère |
| `zahlen` | seulement les nombres, le texte entre eux est ignoré |
| `enthaelt` | la sortie contient la valeur attendue |
| `regex` | la sortie correspond à l'expression régulière |
| `programm` | un programme de contrôle décide |

Avec `suche` (recherche), seuls certains passages de la sortie comptent. Chaque ligne est une expression régulière ; on compare ses occurrences ou les groupes entre parenthèses. Toutes les expressions comptent autant, les occurrences supplémentaires ne gênent pas :

```
vergleich=zahlen
suche
> (?i)betrag\D*?(-?\d+[.,]\d+)
> (?i)winkel\D*?(-?\d+[.,]\d+)
```

### Fichiers

`datei` place un autre fichier dans le dossier de travail pour un test, `ergebnis` compare un fichier que le programme doit écrire. Sans lignes, c'est le fichier de la solution modèle qui compte.

```
=== ausgabe Andere Noten | punkte 2 | versteckt ===
datei noten.txt
> 1
> 5
ergebnis statistik.txt
```

### Test de méthodes

Chaque ligne contient un appel et son résultat. Sans résultat, c'est la solution modèle qui compte. Des instructions peuvent précéder la dernière expression :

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

Toutes les méthodes de test comptent autant. Les élèves voient le nom indiqué dans `@DisplayName`.

### Programme de contrôle

Un programme de contrôle juge les sorties qui changent à chaque fois, par exemple des nombres aléatoires. Chaque appel de `punkte` est un critère, son texte figure dans le commentaire de l'évaluation.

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

| Méthode | Résultat |
|---|---|
| `ausgabe()`, `zeilen()`, `zahlen()` | sortie du programme sous forme de texte, de lignes ou de nombres |
| `eingabe()`, `argumente()` | entrée et arguments du test |
| `hatDatei(name)`, `datei(name)` | fichiers après l'exécution |
| `rueckgabewert()` | code de retour du programme, normalement 0 |
| `punkte(1, rempli, text)` | critère avec tous les points ou aucun |
| `punkte(3, 1.5, text)` | critère avec points partiels |

## Règles

```
=== regeln Rekursion statt Schleife | punkte 1 ===
verboten=java.util.stream, Arrays.sort
> rekursion >= 1
> schleife = 0
```

`verboten` (interdit) énumère des paquets, des classes et des méthodes. `erlaubt` (autorisé) interdit tout le reste sauf `java.lang`. En cas d'infraction, le programme n'est pas exécuté et la remise reçoit 0 point. Avec `pflicht` (obligatoire) à la place des points, cela vaut aussi pour les lignes avec des éléments du langage.

| Élément du langage | Signification |
|---|---|
| `for`, `foreach`, `while`, `do`, `schleife` | types de boucles séparés ou tous ensemble |
| `if`, `switch`, `bedingt` | branchements, `bedingt` est l'opérateur `?:` |
| `break`, `continue`, `try`, `throw`, `lambda`, `feld`, `rekursion` | comme le nom l'indique, `feld` est la création d'un tableau, `rekursion` la récursivité |
| `vererbung`, `implementiert`, `abstrakt` | classes avec `extends`, `implements`, `abstract` |
| `methode`, `konstruktor`, `klasse`, `interface`, `enum`, `record` | nombre de déclarations, avec un nom si souhaité : `methode ggt = 1` |
| `aufruf NAME` | appels d'une méthode, par exemple `aufruf Math.sqrt = 0` |
| `wort NAME` | mot-clé ou nom dans le code source, sans les commentaires ni les chaînes |

## Style

| Réglage | Signification |
|---|---|
| `javadoc=` | `klassen`, `konstruktoren`, `methoden`, `parameter`, `rueckgabe` (retour), `felder` (attributs), `ausnahmen` (exceptions) ou `ja`, `nein` |
| `main=ja`, `privat=ja` | `main` et les parties privées ont aussi besoin d'un commentaire |
| `woerter=2` | nombre minimal de mots d'une description, avec 0 le nom suffit |
| `namen=` | `klassen`, `methoden`, `variablen`, `konstanten`, `pakete` ou `ja`, `nein` |
| `formelzeichen=ja` | les noms de variables courts comme U ou R1 sont autorisés |
| `erlaubt=X_neu` | noms autorisés malgré tout |
| `zeilen=40`, `ebenen=4`, `unbenutzt=ja` | longueur et imbrication maximales d'une méthode, variables inutilisées |

Seul ce que les élèves peuvent modifier est contrôlé. Les règles et le style ne comptent que si au moins une partie des tests réussit.

## Vérifier l'exercice

**Aufgabe prüfen** (vérifier l'exercice) dans l'onglet **Prüfen** évalue la solution modèle et le modèle inchangé avec tous les tests. La solution modèle devrait obtenir tous les points, le modèle aucun. Remettre le modèle inchangé donne toujours 0 point.

## Comparer les travaux rendus

Dans les résultats d'un test, cliquer sur l'en-tête de la question et choisir **Comparer les travaux des élèves**. Les paires les plus semblables sont en haut, les passages identiques ont la même couleur dans les deux programmes.

- C'est la structure des programmes qui est comparée. D'autres noms, une autre mise en forme, des commentaires ou un autre ordre des méthodes n'y changent rien, et le code fourni ne compte pas.
- Le résultat n'est qu'une indication et ne change aucun point. Dans les petits exercices, les solutions correctes se ressemblent souvent d'elles-mêmes ; ces paires portent la mention **peu de code**. La **similitude habituelle** de toutes les paires aide à situer les valeurs.
- Les travaux vides, inchangés ou illisibles ne sont pas comparés, ni plusieurs essais d'une même personne entre eux.
- Seuls les travaux de ce test sont comparés. Le plugin ne reçoit aucun nom et n'enregistre rien.

## Exercices du plugin SourceCode {#sourcecode}

Dans le plugin de la question, remplacer le type `SourceCode` par `Java` et ouvrir la boîte de configuration : la solution modèle, les tests, les mots-clés, les classes autorisées et les points sont repris ; après l'enregistrement, l'exercice est au nouveau format. Le nom du plugin reste le même et le texte de la question ne change pas. Dans l'onglet **Aufgabe**, **Aus dem Plugin SourceCode** fait la même chose avec un texte collé.

L'onglet **Prüfen** montre ce qui n'a pas été repris. Y choisir ensuite **Aufgabe prüfen**, car le nouveau plugin est plus strict : les programmes faux ne reçoivent plus de points pour le seul style.

## Code source dans l'énoncé

`[PIG name ""]` montre tous les fichiers visibles, `[PIG name "Main.java"]` un seul d'entre eux, avec `w60` à 60 % de la largeur. `[PIG name "demo"]` est un programme à essayer sans remise.

## Limites

- Un programme n'a pas accès au réseau et ne peut utiliser que son propre dossier de travail.
- L'évaluation autorise 5 secondes de temps de calcul et 64 Mo de mémoire ; exécuté avec saisie, un programme tourne au plus deux minutes.
- Les fenêtres (Swing, JavaFX) ne sont pas possibles.
- Un exercice comporte au plus 40 fichiers, 60 tests et 200 appels de méthodes.
{% endraw %}
