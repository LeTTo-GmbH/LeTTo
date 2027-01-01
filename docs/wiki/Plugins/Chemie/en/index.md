# Chemie – formulas, elements, molecules and crystals
Chemie shows formulas, chemical equations, the periodic table, atomic models, molecules, crystal lattices and hazard symbols. Most of them can also be answered by students and are marked automatically.

[Deutsch](../index.md) · **English** · [Français](../fr/index.md) · [Español](../es/index.md)

![Structural formula, 3D molecule, crystal lattice and orbital](../molekuele.png)

*Structural formula, 3D molecule, crystal lattice and orbital*

![Students draw a molecule, also with a finger on a phone](../zeichnen.png)

*Students draw a molecule, also with a finger on a phone*

![Configuration dialog with templates and matching settings](../dialog.png)

*Configuration dialog with templates and matching settings*

{% raw %}
Each line contains one setting <code>name = value</code>; several in one line are separated by a semicolon. Comments start with <code>//</code>. Question variables are written as <code>{name}</code>; <code>wahl({n}, HCl, H2SO4, HNO3)</code> selects a text by a number from a dataset.

```text
molekuel = Ethanol
eingabe = zeichnen
```

<code>[PIG Chemie1 ""]</code> shows the configured picture. One plugin is enough for many pictures: <code>[PIG Chemie1 "H2SO4"]</code> or <code>[PIG Chemie1 "molekuel=Ethanol;3d;w50"]</code> shows what is given. <code>w50</code> is the width in percent. For a question, <code>[PIG Chemie1 "loesung"]</code> shows the solution; use it only in the worked solution or the feedback.

## Formulas and equations

| Setting | Meaning |
|---|---|
| <code>formel = H2SO4</code> | formula, also the solution for <code>eingabe = formel</code>; separate several accepted notations with <code>&#124;</code> |
| <code>gleichung = 2 H2 + O2 -&gt; 2 H2O</code> | chemical equation |
| <code>ausgleichen = ja</code> | calculates the smallest integer coefficients |
| <code>zeige = masse</code> | formula with molar mass; <code>stellen = 2</code> sets the decimal places |
| <code>stellen = 2</code> | decimal places of the molar mass |
| <code>text = Schwefelsäure:</code> | text before the formula or above the picture |
| <code>groesse = 24</code> | font size of the formula |

## How to write formulas

| Notation | Meaning |
|---|---|
| <code>SO4^2-  Na+  [Cu(NH3)4]^2+</code> | charge at the end; <code>SO42-</code> and <code>Fe3+</code> are understood too, always write <code>^</code> after indices with several digits |
| <code>CuSO4*5H2O</code> | water of crystallisation |
| <code>^14C  ^{14}_{6}C</code> | mass number and atomic number |
| <code>CH3-CH2-OH  CH2=CH2  CH#CH</code> | single, double and triple bond |
| <code>NaCl(aq)</code> | state: <code>(s)</code> solid, <code>(l)</code> liquid, <code>(g)</code> gaseous, <code>(aq)</code> dissolved in water |
| <code>-&gt;  &lt;=&gt;  &lt;-&gt;</code> | reaction, equilibrium, resonance; text at the arrow: <code>-&gt;[above][below]</code> |

## Elements and atoms

| Setting | Meaning |
|---|---|
| <code>periodensystem = ja</code> | periodic table; <code>hauptgruppen</code> shows only the eight main groups |
| <code>perioden = 1-4</code> | only these periods |
| <code>faerben = kategorie</code> | colours by <code>kategorie</code> (category), <code>block</code>, <code>en</code> (electronegativity), <code>zustand</code> (state at 20 °C) or <code>nein</code> (none) |
| <code>markiere = Na, gruppe 17</code> | red frame around elements; also <code>periode 2</code>, <code>block d</code>, <code>edelgase</code> (noble gases) |
| <code>verdecke = Na, Cl</code> | question mark instead of the symbol |
| <code>namen = ja</code> | element names; numbers for <code>ghs</code>, name and wavenumber for <code>schwingung</code> |
| <code>masse = nein</code> | show or hide the atomic masses |
| <code>legende = nein</code> | no legend |
| <code>atom = ^23Na</code> | shell model; ions as <code>Na+</code>, neutrons only with a mass number |
| <code>konfiguration = Fe</code> | electron configuration; <code>darstellung = kaesten</code> (boxes), <code>text</code> or <code>edelgas</code> (noble gas core) |
| <code>orbital = 2pz</code> | orbital: <code>1s</code>, <code>2px</code>, <code>2py</code>, <code>2pz</code>, <code>3dxy</code>, <code>3dxz</code>, <code>3dyz</code>, <code>3dx2-y2</code>, <code>3dz2</code>. It shows the angular part; the colours are the signs. |

## Molecules

| Setting | Meaning |
|---|---|
| <code>molekuel = Ethanol</code> | German name or formula of a common substance, or a SMILES text such as <code>CC(=O)O</code>, as given by PubChem or Wikipedia |
| <code>darstellung = skelett</code> | <code>skelett</code> (skeletal), <code>valenz</code> (all atoms), <code>lewis</code> (with electron pairs) or <code>3d</code> for rotating |
| <code>stil = kugelstab</code> | 3D pictures: <code>kugelstab</code> (ball and stick), <code>kalotten</code> (space-filling) or <code>staebe</code> (sticks) |
| <code>drehen = ja</code> | 3D pictures rotate by themselves |
| <code>nummern = ja</code> | atom numbers for <code>loesung = atome 2, 3</code> |
| <code>schwingung = H2O</code> | molecular vibration of <code>H2O</code>, <code>CO2</code>, <code>SO2</code>, <code>NH3</code>, <code>HCl</code> or <code>N2</code> |
| <code>mode = 1</code> | number of the vibration |

## Crystals and hazard symbols

| Setting | Meaning |
|---|---|
| <code>gitter = NaCl</code> | type <code>sc</code>, <code>krz</code> (bcc), <code>kfz</code> (fcc), <code>hdp</code> (hcp), <code>diamant</code>, <code>graphit</code>, <code>zinkblende</code>, <code>fluorit</code> or a substance such as <code>NaCl</code>, <code>CsCl</code>, <code>ZnS</code>, <code>CaF2</code>, <code>MgO</code>, <code>Fe</code>, <code>Cu</code>, <code>Mg</code>, <code>Si</code> |
| <code>zellen = 2</code> | 1 to 3 unit cells in each direction |
| <code>ghs = 2, 6</code> | hazard symbols: 1 explosive, 2 flammable, 3 oxidising, 4 gas under pressure, 5 corrosive, 6 toxic, 7 irritant, 8 health hazard, 9 environmental hazard. Simplified drawings, not for labelling containers. |

## Student input

| Setting | Meaning |
|---|---|
| <code>eingabe = formel</code> | type a formula |
| <code>eingabe = koeffizienten</code> | balance an equation; the solution is calculated if no coefficients are given |
| <code>eingabe = gleichung</code> | type the whole equation |
| <code>eingabe = element</code> | tap elements in the periodic table, solution e.g. <code>loesung = gruppe 17</code> |
| <code>eingabe = felder</code> | fill in hidden element symbols given in <code>verdecke</code> |
| <code>eingabe = atom</code> | give protons, neutrons and electrons per shell for <code>atom</code> |
| <code>eingabe = konfiguration</code> | place electrons in boxes, or type them with <code>darstellung = text</code> |
| <code>eingabe = zeichnen</code> | draw the molecule; <code>bewertung = struktur</code> (default), <code>raum</code> with wedge bonds or <code>summe</code> |
| <code>eingabe = isomer</code> | draw isomers of the molecular formula in <code>formel</code>; <code>anzahl = 2</code> different ones, a molecule given in <code>molekuel</code> does not count |
| <code>eingabe = markieren</code> | tap atoms or bonds. <code>loesung</code>: <code>chiral</code>, <code>hydroxy</code>, <code>carbonyl</code>, <code>carboxy</code>, <code>aldehyd</code>, <code>keto</code>, <code>ester</code>, <code>ether</code>, <code>amino</code>, <code>amid</code>, <code>nitro</code>, <code>halogen</code>, <code>aromat</code>, <code>doppelbindung</code> (double bond), <code>polar</code>, an element or <code>atome 2, 3</code> |
| <code>eingabe = oxidationszahlen</code> | oxidation numbers for <code>formel</code> or <code>molekuel</code> |
| <code>eingabe = elektronenpaare</code> | add lone pairs and charges to <code>molekuel</code> |
| <code>eingabe = ghs</code> | tap the matching hazard symbols |
| <code>loesung = gruppe 17</code> | solution for <code>eingabe = element</code> and <code>markieren</code> |
| <code>vorgabe = edukte</code> | for <code>eingabe = gleichung</code>: <code>edukte</code> (reactants) or <code>produkte</code> (products) are given |
| <code>oxidation = +1, +7, -2</code> | give the oxidation numbers if the formula does not determine them |
| <code>anzahl = 2</code> | number of isomers |
| <code>elemente = C, H, O</code> | offer only these elements in the drawing area |

## Marking

| Setting | Meaning |
|---|---|
| <code>bewertung = summe</code> | formulas: atoms and charge count (default); <code>schreibweise</code>: order and brackets count too |
| <code>vielfache = 50%</code> | points if an equation is balanced but not with the smallest numbers: <code>ja</code> (all, default), <code>nein</code> (none) or a share |
| <code>zustand = ja</code> | the state must be given |
| <code>teilpunkte = nein</code> | only a fully correct answer counts; for drawings <code>teilpunkte = 40%</code> sets the share for the correct molecular formula (default 25 %) |
| <code>tautomere = ja</code> | tautomers are accepted in drawings |

## Calculations

| Call | Result |
|---|---|
| <code>plugin("Chemie1","M","H2SO4")</code> | molar mass; without a formula that of the configuration. With unit: <code>n*1'mol'*plugin("Chemie1","M")</code> |
| <code>plugin("Chemie1","koeffizient","O2")</code> | coefficient in the configured equation |
| <code>plugin("Chemie1","anteil","H2SO4","O")</code> | mass fraction; <code>anzahl</code> gives the number of atoms |
| <code>plugin("Chemie1","Z","Fe")</code> | atomic number; likewise <code>en</code>, <code>gruppe</code>, <code>periode</code>, <code>valenz</code>, <code>ladung</code> |
| <code>plugin("Chemie1","oxidation","KMnO4","Mn")</code> | oxidation number |
| <code>plugin("Chemie1","gitter","NaCl","kz")</code> | crystal lattice: <code>kz</code> coordination number, <code>atome</code> per cell, <code>packung</code> packing density, <code>dichte</code> density, <code>kante</code> cell edge, <code>abstand</code> distance |

Partial marks: half for a formula with wrong charge or notation. Equation: half for the correct substances, half for the coefficients. In selections each wrong choice cancels a correct one.

The atomic masses are abridged IUPAC values; for elements without a stable isotope the mass number of the longest-lived one. 3D shapes are calculated and may differ slightly from measured values.

{% endraw %}

## Notes
Molecular shapes and the comparison of drawn molecules are calculated on the server with the free library [OpenChemLib](https://github.com/Actelion/openchemlib) (BSD licence). The browser loads nothing from other servers, and the solution of a question stays on the server. All pictures can be printed; questions are printed with the answer or with space for it. Proteins, polymers and the recognition of systematic names are not included.

[Plugins](../../index.md)
