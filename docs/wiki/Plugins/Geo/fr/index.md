# Geo – cartes géographiques

Geo dessine des cartes du monde, des continents et de pays. L’Autriche dispose aussi de ses Länder et districts, l’Allemagne de ses Länder et la Suisse de ses cantons. La carte ne contient que les couches choisies, avec ou sans noms.

[Deutsch](../index.md) · [English](../en/index.md) · **Français** · [Español](../es/index.md)

![Carte muette : les élèves glissent les étiquettes sur les numéros](../stumme-karte.png)

*Carte muette : les élèves glissent les étiquettes sur les numéros*

{% raw %}

## Créer une carte muette

1. Créer dans la question un plugin de type <code>Geo</code>, p. ex. <code>Geo1</code>.
2. Dans la boîte de configuration, choisir un modèle ou sélectionner les objets demandés dans la partie carte muette et essayer la question partielle dans l’aperçu.
3. Insérer une question partielle dans l’énoncé et lui attribuer le plugin <code>Geo1</code>. La carte fait alors partie de la question partielle, une image séparée n’est pas nécessaire.
4. Les points de la question partielle sont répartis également entre les cibles.
5. Pour la solution, écrire <code>[PIG Geo1 "lösung"]</code> dans le feedback général.

## Paramètres

Chaque ligne contient un paramètre <code>nom = valeur</code> ; un point-virgule sépare plusieurs paramètres sur une ligne. Les noms des paramètres, des couches et des lieux sont en allemand. Les commentaires commencent par <code>//</code> et vont jusqu’à la fin de la ligne ou au prochain point-virgule ; les variables de la question s’insèrent avec <code>{nom}</code>. Les mêmes paramètres peuvent figurer dans la balise PIG et ne valent alors que pour cette image, p. ex. <code>[PIG Geo1 "beschriftung=aus;w50"]</code>.

| Paramètre | Signification |
|---|---|
| <code>karte = europa</code> | <code>welt</code>, <code>europa</code>, <code>afrika</code>, <code>asien</code>, <code>nordamerika</code>, <code>südamerika</code>, <code>ozeanien</code>, <code>antarktis</code>, un pays, un Land (Autriche, Allemagne), un canton ou un district autrichien |
| <code>ausschnitt = 12,38,30,48</code> | extrait libre au lieu de <code>karte</code> : ouest, sud, est, nord en degrés |
| <code>ebenen = länder, flüsse</code> | <code>länder</code>, <code>bundesländer</code>, <code>bezirke</code>, <code>hauptstädte</code>, <code>städte</code>, <code>flüsse</code>, <code>seen</code>, <code>meere</code>, <code>gebirge</code>, <code>gipfel</code>, <code>gradnetz</code> (pays, Länder, districts, capitales, villes, cours d’eau, lacs, mers, massifs, sommets, méridiens et parallèles) |
| <code>beschriftung = aus</code> | noms : <code>an</code>, <code>aus</code> (oui, non) ou les couches dont les noms sont affichés, p. ex. <code>beschriftung = länder, meere</code> |
| <code>flüsse = Donau, Inn</code> | n’afficher que ces éléments de la couche ; de même <code>länder</code>, <code>städte</code>, <code>seen</code> … |
| <code>hervorheben = Ungarn, Donau: blau</code> | colorer des éléments : rot, orange, gelb, grün, blau, hellblau, violett, rosa, braun, grau, schwarz, weiß ou <code>#rrggbb</code> |
| <code>detail = viel</code> | nombre de cours d’eau, lacs, villes … : <code>wenig</code>, <code>normal</code>, <code>viel</code>, <code>sehr viel</code> (peu, normal, beaucoup, très nombreux) |
| <code>farben = einfarbig</code> | tous les pays d’une seule couleur |
| <code>umgebung = aus</code> | omettre les pays hors de la carte choisie |
| <code>größe = 800x600</code> | largeur et hauteur en pixels ; sans hauteur, elle résulte de la carte |
| <code>titel = Europa</code> | titre |
| <code>quelle = aus</code> | masquer la source des données. Les cartes d’Autriche contiennent des données sous licence CC BY 4.0 ; la source doit alors être citée ailleurs. |
| <code>w50</code> | affichage à 50&nbsp;% de la largeur |

## Cartes thématiques

<code>thema</code> colore les territoires selon la population ou la langue et affiche une légende sous la carte. Les pays ayant plusieurs langues officielles sont rayés.

| Paramètre | Signification |
|---|---|
| <code>thema = dichte</code> | <code>einwohner</code> (population), <code>dichte</code> (habitants par km²), <code>sprachen</code> (langues officielles) ou <code>sprachgruppen</code> (groupes de langues). La couche suit un deux-points : <code>thema = dichte: bezirke</code>. Avec <code>thema = einwohner: städte</code>, les villes sont des cercles dont la surface correspond à la population. Pour les langues, on y indique celles qui ont leur propre couleur, 8 au maximum : <code>thema = sprachen: Deutsch, Italienisch</code>. |
| <code>klassen = 50, 100, 200</code> | limites des classes, aussi <code>1 Mio, 10 Mio</code> (millions) ; un seul nombre de 2 à 7 est le nombre de classes. Sinon, Geo choisit des limites rondes. |
| <code>werte = an</code> | valeur sous le nom : <code>an</code> (comme le thème), <code>aus</code> (non), <code>einwohner</code>, <code>dichte</code>, <code>sprachen</code> ou <code>sprachgruppen</code>, aussi avec une couche et sans thème. Les langues officielles sont toujours affichées par défaut. |
| <code>legende = aus</code> | pas de légende |

![Carte thématique : habitants par km² dans les districts d'Autriche](../dichte.png)

*Carte thématique : habitants par km² dans les districts d'Autriche*

## Boîte de configuration

![Boîte de configuration avec aperçu](../dialog.png)

*Boîte de configuration avec aperçu*

Les boutons au-dessus du texte ouvrent des champs pour la carte, les couches, le thème, la carte muette et la présentation. Ils ne modifient que les lignes concernées ; texte et champs sont équivalents. Les listes de noms contiennent ce qui est visible sur la carte choisie. Sous <b>Carte muette</b>, la question peut être essayée dans l’aperçu. Les messages, p. ex. sur des noms inconnus, apparaissent sur fond jaune. Ctrl+Espace affiche l’aide du mot au curseur.

## Carte muette

Avec <code>zuordnen</code>, la carte montre des cibles numérotées sans noms. Dans une question partielle du plugin, les élèves reçoivent des étiquettes à glisser sur la carte. Ils peuvent aussi toucher une étiquette, puis sa cible. Les petites cibles s’agrandissent avec <code>+</code>. Chaque cible correcte compte autant.

| Paramètre | Signification |
|---|---|
| <code>zuordnen = hauptstädte: Wien, Rom</code> | cibles d’une couche ; sans noms (<code>zuordnen = flüsse</code>) toutes celles qui sont visibles, 60 au maximum. Avec <code>zuordnen = Ungarn, Donau, Alpen</code>, Geo trouve lui-même la couche. Plusieurs lignes se complètent. |
| <code>zuordnen = sprachen: Österreich, Polen</code> | Les étiquettes montrent une valeur au lieu du nom : <code>sprachen</code>, <code>sprachgruppen</code>, <code>einwohner</code> ou <code>dichte</code> ; avec <code>sprachen: länder</code> pour tous les pays visibles. Des étiquettes identiques sont interchangeables. La carte ne révèle pas la valeur demandée. |
| <code>ablenker = Mailand, Lyon</code> | étiquettes supplémentaires qui n’appartiennent à aucune cible |
| <code>anzahl = 8</code> | ne demander que ce nombre de cibles, choisies au hasard |
| <code>zufall = {z}</code> | valeur initiale du choix. Avec une variable de la question, chaque jeu de données a d’autres cibles. |
| <code>lösung</code> | carte avec les noms au lieu des numéros, p. ex. dans le feedback : <code>[PIG Geo1 "lösung"]</code> |

Les couches demandées ne portent pas de noms, sauf si <code>beschriftung</code> est indiqué. Un nom demandé n’apparaît jamais sur la carte.

À l’impression, les étiquettes figurent sous la carte comme liste de mots, avec une ligne à remplir pour chaque numéro ; pour une réponse remise, les noms attribués y sont inscrits.

## Exemples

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

## Remarques

- Les noms sans place suffisante sont omis ; les petits pays reçoivent leur code. Solution : une carte plus grande ou un extrait plus petit.
- Sans noms affichés, ceux-ci ne figurent pas non plus dans le code source de la page.
- Les noms sur la carte sont en allemand, même si LeTTo est utilisé dans une autre langue.
- Les frontières suivent le droit international : la Crimée appartient à l’Ukraine, le Kosovo est un État, Chypre n’est pas divisée.
- Les chiffres de population proviennent de Wikidata, pour certains pays de Natural Earth ; l’année figure sous la carte. Les valeurs sont arrondies. Les langues sont les langues officielles de tout le pays, non leur répartition.

## Sources des données

Natural Earth (domaine public) ; Statistik Austria – data.statistik.gv.at (CC BY 4.0, simplifié) ; Gesamtgewässernetz, Umweltbundesamt/BMLUK (CC BY 4.0, simplifié) ; Wikidata (CC0).

{% endraw %}

[Plugins](../../index.md)
