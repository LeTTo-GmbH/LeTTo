# Chemie – formules, éléments, molécules et cristaux
Chemie affiche des formules, des équations chimiques, le tableau périodique, des modèles d’atomes, des molécules, des réseaux cristallins et des pictogrammes de danger. La plupart existent aussi comme question avec correction automatique.

[Deutsch](../index.md) · [English](../en/index.md) · **Français** · [Español](../es/index.md)

![Formule développée, molécule 3D, réseau cristallin et orbitale](../molekuele.png)

*Formule développée, molécule 3D, réseau cristallin et orbitale*

![Les élèves dessinent une molécule, aussi au doigt sur un téléphone](../zeichnen.png)

*Les élèves dessinent une molécule, aussi au doigt sur un téléphone*

![Boîte de configuration avec modèles et réglages adaptés](../dialog.png)

*Boîte de configuration avec modèles et réglages adaptés*

{% raw %}
Chaque ligne contient un réglage <code>nom = valeur</code> ; un point-virgule en sépare plusieurs sur une ligne. Les commentaires commencent par <code>//</code>. Les variables de la question s’écrivent <code>{nom}</code> ; <code>wahl({n}, HCl, H2SO4, HNO3)</code> choisit un texte selon un nombre d’un jeu de données.

```text
molekuel = Ethanol
eingabe = zeichnen
```

<code>[PIG Chemie1 ""]</code> affiche l’image configurée. Un seul plugin suffit pour plusieurs images : <code>[PIG Chemie1 "H2SO4"]</code> ou <code>[PIG Chemie1 "molekuel=Ethanol;3d;w50"]</code> affiche ce qui est indiqué. <code>w50</code> est la largeur en pour cent. Pour une question, <code>[PIG Chemie1 "loesung"]</code> affiche la solution, à réserver au corrigé ou au commentaire.

## Formules et équations

| Réglage | Signification |
|---|---|
| <code>formel = H2SO4</code> | formule, aussi solution pour <code>eingabe = formel</code> ; séparer plusieurs écritures admises par <code>&#124;</code> |
| <code>gleichung = 2 H2 + O2 -&gt; 2 H2O</code> | équation chimique |
| <code>ausgleichen = ja</code> | calcule les plus petits coefficients entiers |
| <code>zeige = masse</code> | formule avec masse molaire ; <code>stellen = 2</code> fixe les décimales |
| <code>stellen = 2</code> | décimales de la masse molaire |
| <code>text = Schwefelsäure:</code> | texte avant la formule ou au-dessus de l’image |
| <code>groesse = 24</code> | taille de la formule |

## Écriture des formules

| Notation | Signification |
|---|---|
| <code>SO4^2-  Na+  [Cu(NH3)4]^2+</code> | charge à la fin ; <code>SO42-</code> et <code>Fe3+</code> sont aussi compris, toujours écrire <code>^</code> après un indice à plusieurs chiffres |
| <code>CuSO4*5H2O</code> | eau de cristallisation |
| <code>^14C  ^{14}_{6}C</code> | nombre de masse et numéro atomique |
| <code>CH3-CH2-OH  CH2=CH2  CH#CH</code> | liaison simple, double et triple |
| <code>NaCl(aq)</code> | état : <code>(s)</code> solide, <code>(l)</code> liquide, <code>(g)</code> gazeux, <code>(aq)</code> dissous dans l’eau |
| <code>-&gt;  &lt;=&gt;  &lt;-&gt;</code> | réaction, équilibre, mésomérie ; texte sur la flèche : <code>-&gt;[dessus][dessous]</code> |

## Éléments et atomes

| Réglage | Signification |
|---|---|
| <code>periodensystem = ja</code> | tableau périodique ; <code>hauptgruppen</code> n’affiche que les huit groupes principaux |
| <code>perioden = 1-4</code> | seulement ces périodes |
| <code>faerben = kategorie</code> | couleurs selon <code>kategorie</code> (catégorie), <code>block</code> (bloc), <code>en</code> (électronégativité), <code>zustand</code> (état à 20 °C) ou <code>nein</code> (aucune) |
| <code>markiere = Na, gruppe 17</code> | encadrer des éléments en rouge ; aussi <code>periode 2</code>, <code>block d</code>, <code>edelgase</code> (gaz nobles) |
| <code>verdecke = Na, Cl</code> | point d’interrogation au lieu du symbole |
| <code>namen = ja</code> | noms des éléments ; numéros pour <code>ghs</code>, nom et nombre d’onde pour <code>schwingung</code> |
| <code>masse = nein</code> | afficher ou masquer les masses atomiques |
| <code>legende = nein</code> | pas de légende |
| <code>atom = ^23Na</code> | modèle en couches ; ions avec <code>Na+</code>, neutrons seulement avec le nombre de masse |
| <code>konfiguration = Fe</code> | configuration électronique ; <code>darstellung = kaesten</code> (cases), <code>text</code> ou <code>edelgas</code> (gaz noble) |
| <code>orbital = 2pz</code> | orbitale : <code>1s</code>, <code>2px</code>, <code>2py</code>, <code>2pz</code>, <code>3dxy</code>, <code>3dxz</code>, <code>3dyz</code>, <code>3dx2-y2</code>, <code>3dz2</code>. La partie angulaire est représentée, les couleurs sont les signes. |

## Molécules

| Réglage | Signification |
|---|---|
| <code>molekuel = Ethanol</code> | nom allemand ou formule d’une substance courante, ou un texte SMILES comme <code>CC(=O)O</code>, indiqué par PubChem ou Wikipédia |
| <code>darstellung = skelett</code> | <code>skelett</code> (squelette), <code>valenz</code> (tous les atomes), <code>lewis</code> (avec doublets) ou <code>3d</code> à tourner |
| <code>stil = kugelstab</code> | images 3D : <code>kugelstab</code> (boules et bâtons), <code>kalotten</code> (compact) ou <code>staebe</code> (bâtons) |
| <code>drehen = ja</code> | les images 3D tournent toutes seules |
| <code>nummern = ja</code> | numéros des atomes pour <code>loesung = atome 2, 3</code> |
| <code>schwingung = H2O</code> | vibration moléculaire de <code>H2O</code>, <code>CO2</code>, <code>SO2</code>, <code>NH3</code>, <code>HCl</code> ou <code>N2</code> |
| <code>mode = 1</code> | numéro de la vibration |

## Cristaux et pictogrammes de danger

| Réglage | Signification |
|---|---|
| <code>gitter = NaCl</code> | type <code>sc</code>, <code>krz</code> (cubique centré), <code>kfz</code> (cubique à faces centrées), <code>hdp</code> (hexagonal compact), <code>diamant</code>, <code>graphit</code>, <code>zinkblende</code>, <code>fluorit</code> ou une substance comme <code>NaCl</code>, <code>CsCl</code>, <code>ZnS</code>, <code>CaF2</code>, <code>MgO</code>, <code>Fe</code>, <code>Cu</code>, <code>Mg</code>, <code>Si</code> |
| <code>zellen = 2</code> | 1 à 3 mailles par direction |
| <code>ghs = 2, 6</code> | pictogrammes : 1 explosif, 2 inflammable, 3 comburant, 4 gaz sous pression, 5 corrosif, 6 toxique, 7 irritant, 8 danger pour la santé, 9 danger pour l’environnement. Dessins simplifiés, pas pour étiqueter des récipients. |

## Réponse des élèves

| Réglage | Signification |
|---|---|
| <code>eingabe = formel</code> | saisir une formule |
| <code>eingabe = koeffizienten</code> | équilibrer une équation ; la solution est calculée si aucun coefficient n’est indiqué |
| <code>eingabe = gleichung</code> | saisir l’équation complète |
| <code>eingabe = element</code> | toucher des éléments du tableau périodique, solution p. ex. <code>loesung = gruppe 17</code> |
| <code>eingabe = felder</code> | compléter les symboles masqués indiqués dans <code>verdecke</code> |
| <code>eingabe = atom</code> | indiquer protons, neutrons et électrons par couche pour <code>atom</code> |
| <code>eingabe = konfiguration</code> | placer les électrons dans des cases, ou les saisir avec <code>darstellung = text</code> |
| <code>eingabe = zeichnen</code> | dessiner la molécule ; <code>bewertung = struktur</code> (par défaut), <code>raum</code> avec liaisons en coin ou <code>summe</code> |
| <code>eingabe = isomer</code> | dessiner des isomères de la formule brute dans <code>formel</code> ; <code>anzahl = 2</code> différents, la molécule de <code>molekuel</code> ne compte pas |
| <code>eingabe = markieren</code> | toucher des atomes ou des liaisons. <code>loesung</code> : <code>chiral</code>, <code>hydroxy</code>, <code>carbonyl</code>, <code>carboxy</code>, <code>aldehyd</code>, <code>keto</code>, <code>ester</code>, <code>ether</code>, <code>amino</code>, <code>amid</code>, <code>nitro</code>, <code>halogen</code>, <code>aromat</code>, <code>doppelbindung</code> (double liaison), <code>polar</code>, un élément ou <code>atome 2, 3</code> |
| <code>eingabe = oxidationszahlen</code> | nombres d’oxydation pour <code>formel</code> ou <code>molekuel</code> |
| <code>eingabe = elektronenpaare</code> | ajouter doublets libres et charges à <code>molekuel</code> |
| <code>eingabe = ghs</code> | toucher les pictogrammes qui conviennent |
| <code>loesung = gruppe 17</code> | solution pour <code>eingabe = element</code> et <code>markieren</code> |
| <code>vorgabe = edukte</code> | pour <code>eingabe = gleichung</code> : <code>edukte</code> (réactifs) ou <code>produkte</code> (produits) sont donnés |
| <code>oxidation = +1, +7, -2</code> | indiquer les nombres d’oxydation si la formule ne les détermine pas |
| <code>anzahl = 2</code> | nombre d’isomères |
| <code>elemente = C, H, O</code> | ne proposer que ces éléments dans la zone de dessin |

## Évaluation

| Réglage | Signification |
|---|---|
| <code>bewertung = summe</code> | formules : atomes et charge comptent (par défaut) ; <code>schreibweise</code> : aussi ordre et parenthèses |
| <code>vielfache = 50%</code> | points si l’équation est équilibrée sans les plus petits nombres : <code>ja</code> (tous, par défaut), <code>nein</code> (aucun) ou une part |
| <code>zustand = ja</code> | l’état doit être indiqué |
| <code>teilpunkte = nein</code> | seule une réponse entièrement juste compte ; pour un dessin, <code>teilpunkte = 40%</code> fixe la part pour la bonne formule brute (25 % par défaut) |
| <code>tautomere = ja</code> | les tautomères sont acceptés dans les dessins |

## Calculs

| Appel | Résultat |
|---|---|
| <code>plugin("Chemie1","M","H2SO4")</code> | masse molaire ; sans formule, celle de la configuration. Avec unité : <code>n*1'mol'*plugin("Chemie1","M")</code> |
| <code>plugin("Chemie1","koeffizient","O2")</code> | coefficient dans l’équation configurée |
| <code>plugin("Chemie1","anteil","H2SO4","O")</code> | fraction massique ; <code>anzahl</code> donne le nombre d’atomes |
| <code>plugin("Chemie1","Z","Fe")</code> | numéro atomique ; de même <code>en</code>, <code>gruppe</code>, <code>periode</code>, <code>valenz</code>, <code>ladung</code> |
| <code>plugin("Chemie1","oxidation","KMnO4","Mn")</code> | nombre d’oxydation |
| <code>plugin("Chemie1","gitter","NaCl","kz")</code> | réseau : <code>kz</code> coordinence, <code>atome</code> par maille, <code>packung</code> compacité, <code>dichte</code> masse volumique, <code>kante</code> arête, <code>abstand</code> distance |

Points partiels : la moitié pour une formule avec charge ou écriture fausse. Équation : moitié pour les bonnes substances, moitié pour les coefficients. Dans les sélections, chaque erreur annule un bon choix.

Les masses atomiques sont des valeurs IUPAC abrégées ; pour les éléments sans isotope stable, le nombre de masse du plus durable. Les formes 3D sont calculées et peuvent différer un peu des mesures.

{% endraw %}

## Remarques
Les formes des molécules et la comparaison des dessins sont calculées sur le serveur avec la bibliothèque libre [OpenChemLib](https://github.com/Actelion/openchemlib) (licence BSD). Le navigateur ne charge rien d’autres serveurs et la solution reste sur le serveur. Toutes les images s’impriment, les questions avec la réponse ou la place pour répondre. Protéines, polymères et reconnaissance des noms systématiques ne sont pas inclus.

[Plugins](../../index.md)
