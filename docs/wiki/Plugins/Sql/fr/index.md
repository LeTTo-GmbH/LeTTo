# Sql – écrire, tester et évaluer des questions de base de données
Avec le plugin **Sql**, les élèves écrivent du SQL pour MySQL, l'essaient sur une base de données consultable et remettent le texte.
L'évaluation se fait sur le serveur, sur plusieurs bases de test, avec des points partiels. Dans un second type de question, les élèves dessinent un diagramme ER.

[Deutsch](../index.md) · [English](../en/index.md) · **Français** · [Español](../es/index.md)

![Texte SQL, résultat et tables de la base](../abfrage.png)

Les diagrammes ER sont créés à partir d'un dump ou de `CREATE TABLE`. Les élèves peuvent aussi les dessiner ; sont évalués les tables, les
colonnes, les clés et les relations.

![Dessiner un diagramme ER](../er-zeichnen.png)

Dans la fenêtre de configuration, la question figure à gauche sous forme de texte, l'aperçu au milieu. **Musterlösung prüfen** (vérifier la
solution modèle) exécute tous les tests, y compris les tests cachés.

![Fenêtre de configuration](../konfiguration.png)

## Conditions sur le serveur
Le plugin fonctionne dans son propre service (`letto-pluginsql`, image `lettohub/letto-service-plugin-sql`) avec son propre serveur MySQL. Il
n'a aucune liaison avec les bases de données de LeTTo, et chaque base d'une question est supprimée après l'exécution. Il s'installe dans le
Setup avec la fonction d'installation d'un service. Il n'est pas installé automatiquement : l'image fait environ 1,4 Go et le service utilise
environ 600 Mo, au plus 2 Go de mémoire. Après la première installation, redémarrer `letto-question` et `letto-edit` pour que le nouveau
plugin soit reconnu. Ne pas réduire `PLUGINSQL_MEMORY_LIMIT` (2G) ; `PLUGINSQL_CPUS` (2.0) limite le temps de calcul.

<!-- hilfe -->
{% raw %}
Les élèves écrivent du SQL pour MySQL, l'essaient sur une base de données consultable et remettent le texte. L'évaluation porte sur plusieurs bases de test : le résultat de la dernière requête, ou l'état de la base après les commandes, doit correspondre à la solution modèle.

Dans un second type de question, [les élèves dessinent un diagramme ER](#zeichnen).

Les boutons, les messages et les mots-clés du plugin sont en allemand. Cette aide reprend les noms allemands et les explique entre parenthèses.

## Utilisation

- **Ausführen** (exécuter, Ctrl+Entrée) exécute tout le texte, ou seulement la sélection si du texte est sélectionné. Chaque exécution repart de la base d'origine.
- **Tests** vérifie la solution sur les bases de test visibles.
- À droite figurent le contenu et la structure des tables ; les colonnes clés sont soulignées.
- Si l'élève peut modifier la base, la partie droite montre le nouvel état des tables après **Ausführen**.
- **ER-Diagramm** montre toutes les tables et leurs relations, **Groß** (grand) l'affiche en pleine page.
- Pendant la saisie, des tables et des colonnes sont proposées ; après `tabelle.` ou `alias.`, seulement les colonnes correspondantes.

## Structure d'une question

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

| Section | Contenu |
|---|---|
| `struktur` | tables et vues, valables pour toutes les bases |
| `datenbank` | contenu de la base que voit l'élève |
| `vorlage` | texte déjà présent dans le champ de saisie. Remis tel quel, il donne 0 point. |
| `loesung` | solution modèle, jamais lisible dans le navigateur |
| `test Name` | base de test, voir ci-dessous |
| `pruefung Name` | vérification de l'état final, voir ci-dessous |
| `regel Name` | règle sur la commande, voir ci-dessous |
| `diagramm` | position des tables dans le diagramme ER, voir ci-dessous |
| `hinweis` | texte sous le champ de saisie |

## Bases de test

Une base de test se compose de la structure et du texte du test. Avec `dazu` (en plus), elle contient aussi le contenu de `datenbank`. Un test sans texte s'exécute sur la base visible. Sans aucune section `test`, la base visible vaut un point.

- `punkte=2` : points du test, sinon 1
- `sichtbar` (visible) : l'élève peut exécuter le test avant la remise. Tous les autres tests sont cachés, leur retour ne cite aucun nombre de la base.

**Conseil :** au moins un test caché avec d'autres données évite que des valeurs écrites en dur soient acceptées. **Musterlösung prüfen** (vérifier la solution modèle) signale les tests peu significatifs.

## Questions avec modifications

Si la solution modèle ne contient pas de requête mais par exemple `INSERT`, `UPDATE` ou `CREATE TABLE`, c'est l'état final qui est comparé : la structure et le contenu de toutes les tables et vues doivent correspondre. Le réglage `erlaubt` doit autoriser les commandes nécessaires.

```
erlaubt=ändern

=== loesung ===
UPDATE schueler SET klasse='4A' WHERE klasse='3A';

=== test Sichtbare Datenbank | punkte=1 | sichtbar ===

=== test Andere Daten | punkte=2 ===
INSERT INTO schueler VALUES (1,'Eva','3A'), (2,'David','2B');
```

- Sont comparés les colonnes, les types de données, NULL, les valeurs par défaut, AUTO_INCREMENT, les clés primaires et étrangères, UNIQUE et les index demandés. L'ordre des colonnes et les noms des clés ne comptent pas.
- `CHECK`, les déclencheurs et les procédures ne sont pas comparés. Une vérification (`pruefung`) montre s'ils fonctionnent.
- Une transaction sans `COMMIT` ne change rien.

## Vérifications

Une vérification (`pruefung`) a ses propres points et doit être juste sur toutes les bases de test. Elle est exécutée même si une commande ultérieure de l'élève échoue. S'il y a des vérifications mais aucune section `test`, seules les vérifications comptent. Avec `punkte=0`, un test sert uniquement de base pour les vérifications.

```
=== pruefung Tabelle kurs | punkte=2 | struktur ===
kurs

=== pruefung Unbekannter Schüler | punkte=1 | fehler ===
INSERT INTO kurs (nr, schueler) VALUES (1, 999);

=== pruefung Anzahl je Klasse | punkte=1 ===
SELECT klasse, COUNT(*) FROM schueler GROUP BY klasse;
```

| Titre | Contenu | Réussie si |
|---|---|---|
| sans ajout | requêtes ou commandes | elles s'exécutent sans erreur et donnent le même résultat qu'après la solution modèle |
| `fehler` (erreur) | commande, p. ex. un `INSERT` | elle échoue pour la même raison qu'après la solution modèle. `fehler=1452,3819` indique les numéros d'erreur admis. |
| `inhalt` (contenu) | noms de tables, vide : toutes | le contenu correspond |
| `struktur` (structure) | noms de tables, vide : toutes | la structure correspond |

Les modifications d'une commande de vérification sont annulées, sauf `CREATE`, `ALTER` et `DROP`. Avec `sichtbar`, l'élève peut exécuter la vérification avant la remise, à condition qu'il existe aussi un test visible.

## Règles sur la commande

```
=== regel Mit Verbund | punkte=1 ===
muss JOIN
ohne UNTERABFRAGE
```

Chaque ligne commence par `muss` (doit contenir) ou `ohne` (sans) ; `oder` (ou) sépare plusieurs possibilités : `muss EXISTS oder IN`. La recherche porte sur des mots entiers et des suites de mots comme `GROUP BY` ou `SELECT *` ; les commentaires et les chaînes de caractères ne comptent pas. `UNTERABFRAGE` (sous-requête) désigne un `SELECT` entre parenthèses.

**Pas de points sans travail :** les règles et vérifications déjà remplies sans solution ne comptent que si autre chose est juste.

## Diagramme ER

Le diagramme est créé à partir des tables de la base visible, donc de `CREATE TABLE` ou d'un dump chargé. Il n'y a de relation que là où figure un `FOREIGN KEY` ; une relation n:m apparaît comme table d'association. Les vues ne figurent pas dans le diagramme.

| Symbole au bout de la ligne | Signification |
|---|---|
| patte d'oie avec cercle | un nombre quelconque, y compris aucun |
| trait avec cercle | au plus un. Du côté de la table cible si la clé étrangère peut être `NULL` ; du côté de la table qui porte la clé étrangère si elle est unique (`UNIQUE`, 1:1). |
| deux traits | exactement un |

Les tables sont disposées automatiquement. Avec **ER-Diagramm** au-dessus de l'aperçu, on peut les déplacer ; leur position est alors notée dans la section `diagramm`, une table par ligne : `schueler 0 120`. Les tables sans ligne sont ajoutées en dessous. **Automatisch anordnen** (disposer automatiquement) supprime la section.

### Modifier les tables dans l'éditeur ER

**ER-Diagramm** au-dessus de l'aperçu, puis **Bearbeiten …** (modifier) ouvre l'éditeur avec les tables de la base visible, y compris celles d'un dump. Un clic sur une table ou une ligne affiche ses propriétés à droite.

- **+ Tabelle** (table) et **+ Spalte** (colonne) ajoutent des éléments. PK = clé primaire, NN = `NOT NULL`, UQ = `UNIQUE`, AI = `AUTO_INCREMENT`. La valeur par défaut est un nombre, un texte ou une fonction comme `CURRENT_TIMESTAMP`.
- **+ Beziehung** (relation) relie deux tables en 1 : n, 1 : 1 ou n : m. La colonne de la clé étrangère est créée automatiquement ; s'il en existe déjà une avec le même nom et le même type, elle est utilisée.
- Pour n : m, une table d'association est créée lors de la validation. Avec **Zwischentabelle jetzt anlegen** (créer la table d'association maintenant), elle peut recevoir ses propres colonnes.
- **Weitere Angaben** (autres clauses) : une clause par ligne comme dans `CREATE TABLE`, p. ex. `CHECK (preis > 0)` ou `UNIQUE (vorname, nachname)`.
- **Übernehmen** (appliquer) essaie les tables dans MySQL et les écrit sous forme de `CREATE TABLE` dans la section `struktur`. `INSERT`, les vues et les déclencheurs sont conservés, les commentaires à l'intérieur de `CREATE TABLE` sont perdus. Si le reste du texte ne correspond plus aux tables, un message apparaît. Ctrl+Z dans le texte annule tout.

Les tables avec des variables `{x}` ou `CREATE TABLE … SELECT` ne se modifient que dans le texte.

### Données de démonstration

**Demodaten …** (données de démonstration) crée de 1 à 200 lignes par table, soit comme contenu de la base visible, soit comme test caché avec d'autres valeurs. Les valeurs dépendent du nom et du type de la colonne (`vorname`, `plz`, `preis`, `geburtsdatum` …) et respectent les clés et les conditions `CHECK`. Les personnes et les adresses sont fictives.

## Questions : dessiner un diagramme ER {#zeichnen}

Avec `eingabe=diagramm`, l'élève dessine des tables, des colonnes et des relations sans écrire de SQL. **Muster …** (modèle) insère une question complète.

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

| Section | Contenu |
|---|---|
| `loesung` | tables de la solution modèle sous forme de `CREATE TABLE`, aussi à partir d'un dump. Elles ne sont jamais lisibles dans le navigateur de l'élève. |
| `vorlage` | tables avec lesquelles l'élève commence, facultatif. Ce qui y est déjà juste ne rapporte pas de points. |
| `namen` | autres noms admis pour les tables et les colonnes, `*` désigne n'importe quelle table |
| `hinweis`, `diagramm` | texte sous le dessin, position des tables |

Les deux diagrammes peuvent aussi être dessinés : **ER-Diagramm** au-dessus de l'aperçu, puis **Bearbeiten …** pour la solution modèle ou **Vorlage bearbeiten …** pour le diagramme de départ.

### Évaluation

`bewertet` (évalué) indique les parties et leurs points ; sans nombre, une partie vaut un point. Les parties non citées ne comptent pas.

| Partie | Par défaut | Ce qui est comparé |
|---|---|---|
| `tabellen` | 1 | noms des tables |
| `spalten` | 1 | colonnes sans les clés étrangères |
| `schluessel` | 1 | clé primaire de chaque table |
| `beziehungen` | 1 | quelles tables sont reliées |
| `kardinalitaeten` | 1 | 1 : 1, 1 : n avec le sens, n : m |
| `pflicht` | 0 | si la relation est facultative (clé étrangère `NULL`) |
| `typen` | 0 | types de données, avec `typen=genau` aussi la longueur. L'élève ne voit les types que si cette partie compte. |

- Chaque partie donne des points au prorata : éléments justes divisés par éléments demandés plus éléments en trop.
- Dans les noms, les majuscules, les trémas (`ä` = `ae`) et les tirets bas ne comptent pas. Dans la table `kunde`, `kunde_id` équivaut à `id`.
- La position des tables et les noms des clés étrangères ne sont pas évalués. Le nom d'une table d'association est libre aussi si sa clé primaire ne se compose que de clés étrangères.
- Une table d'association sans données propres et une relation n : m dessinée sont équivalentes.
- Si une table a un nom faux mais les bonnes colonnes, seul le point du nom est perdu.
- Le retour indique combien d'éléments manquent, mais aucun nom de la solution modèle.

**Musterlösung prüfen** signale les clés primaires manquantes, les tables sans relation et les noms inconnus. **Zeichnung prüfen** (vérifier le dessin) évalue le diagramme dessiné dans l'aperçu : on peut ainsi essayer quelles solutions sont admises.

## Réglages au début

| Réglage | Par défaut | Signification |
|---|---|---|
| `eingabe=diagramm` | sql | L'élève dessine un diagramme ER. Parmi les autres réglages, seuls `bewertet` et `typen` s'appliquent alors. |
| `reihenfolge=ja` | nein | L'ordre des lignes compte. |
| `spaltennamen=ja` | nein | Les noms des colonnes doivent correspondre, sans tenir compte des majuscules. |
| `spaltenfolge=nein` | ja | Les colonnes peuvent être dans un ordre quelconque. |
| `toleranz=0.01` | derniers chiffres | Écart admis pour les nombres, aussi en pour cent : `toleranz=1%` |
| `ausfuehren=nein` | ja | Le texte n'est exécuté qu'après la remise. |
| `tests=nein` | ja | Le résultat des tests visibles n'apparaît qu'après la remise. |
| `diagramm=nein` | ja | L'élève ne voit pas de diagramme ER. |
| `erlaubt=lesen, struktur` | lesen | Commandes autorisées : `lesen` (lire), `aendern` (INSERT, UPDATE, DELETE), `struktur` (CREATE, ALTER, DROP, vues), `prozeduren` (procédures, aussi les déclencheurs) |
| `bewertet=inhalt` | selon la solution modèle | Ce que comparent les tests : `abfrage` (requête), `inhalt` (contenu), `struktur` (structure), aussi plusieurs |
| `typen=ähnlich` | genau | Comparaison des types : `genau` (exact), `ähnlich` (semblable, p. ex. `INT` = `BIGINT`, `VARCHAR(40)` = `VARCHAR(50)`) ou `egal` (ignorer) |
| `zeit=2026-03-15 10:00:00` | heure actuelle | Heure fixe pour `NOW()` et `CURDATE()` |

`ja` signifie oui, `nein` signifie non.

## Variables

`{name}` est remplacé partout par la valeur de la variable de la question, p. ex. `WHERE preis > {grenze}`.

## Images dans l'énoncé

- `[PIG Sql1 ""]` : structure de la base, avec `w60` à 60 % de la largeur
- `[PIG Sql1 "er"]` : diagramme ER, aussi `"er ohne-typen"` (sans types), `"er ohne-spalten"` (sans colonnes) ou seulement avec certaines tables : `"er schueler klasse"`
- `[PIG Sql1 "inhalt"]` : contenu des tables, au plus 25 lignes par table
- `[PIG Sql1 "inhalt schueler"]` : seulement les tables citées
- `[PIG Sql1 "demo"]` : champ de saisie pour essayer, sans remise

Pour les questions où l'on dessine un diagramme ER, les images ne montrent que le diagramme de départ, jamais la solution modèle.

## Limites

Au plus 1 Mo de texte SQL et environ 10 Mo par base, 5 secondes par exécution, 500 lignes affichées et 10 000 lignes évaluées. Un fichier peut être chargé avec **Datei laden** (charger un fichier), y compris un dump de `mysqldump`. Avec un dump contenant tables et données, la section `struktur` reste vide ; d'autres bases de test le complètent alors avec `dazu`.
{% endraw %}
