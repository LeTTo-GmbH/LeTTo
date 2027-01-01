# Musik – écrire, écouter et évaluer la musique
Avec le plugin **Musik**, LeTTo dessine des partitions et les joue. Les élèves écrivent des notes à l’oreille ou selon la consigne, nomment des accords, intervalles et tonalités, complètent des symboles d’accords et trouvent des notes fausses. Le serveur évalue avec des points partiels.

[Deutsch](../index.md) · [English](../en/index.md) · **Français** · [Español](../es/index.md)

voir aussi : [Plugins](../../index.md)

![Dictée mélodique : écouter, écrire des notes, vérifier ses propres notes](../diktat.png)

Dans le dialogue de configuration, les notes sont à gauche sous forme de texte, l’aperçu est au milieu. Les modèles et réglages sont dans la barre au-dessus, **Importer …** lit MusicXML et MIDI.

![Dialogue de configuration](../konfiguration.png)

## Protection des données et de la solution
Les notes d’une dictée sont chiffrées dans l’adresse du fichier son ; le serveur crée le son à l’écoute. Rien n’est enregistré et aucun service externe n’est utilisé. Les fichiers importés ne sont lus que dans le navigateur.

## Structure de la configuration

<!-- erzeugt aus der Hilfe des Plugins, nicht hier aendern -->
{% raw %}
<pre>titel = Chanson
tonart = G-Dur
takt = 3/4
noten = "G" G2 B | "C" c2 A | "D7" F2 A | "G" G3 |]
text = Voi-ci la chan-son d'ac-cords</pre>
<p>Chaque ligne (ou partie s&eacute;par&eacute;e par <code>;</code>) est un r&eacute;glage. Les lignes sans <code>=</code> apr&egrave;s <code>noten</code> ou <code>text</code> les prolongent. Les commentaires commencent par <code>//</code> en d&eacute;but de ligne ou apr&egrave;s une espace. Les variables de la question s&rsquo;ins&egrave;rent avec <code>{nom}</code>, p. ex. <code>tonart = {t}-Dur</code>.</p>
<h2>Notes</h2>
<table border="1" cellpadding="3" style="border-collapse:collapse">
<tr><th>&Eacute;criture</th><th>Signification</th></tr>
<tr><td><code>C D E F G A B</code></td><td>do3 &agrave; si3 ; <code>H</code> est possible au lieu de <code>B</code></td></tr>
<tr><td><code>c d e</code>, <code>c'</code></td><td>do4, r&eacute;4, mi4 et do5</td></tr>
<tr><td><code>C,</code> <code>C,,</code></td><td>do2, do1</td></tr>
<tr><td><code>^F</code> <code>_B</code> <code>=F</code></td><td>di&egrave;se, b&eacute;mol, b&eacute;carre (double <code>^^</code>, <code>__</code>)</td></tr>
<tr><td><code>C2</code> <code>C/</code> <code>C//</code> <code>C3/2</code></td><td>double, moiti&eacute;, quart de la dur&eacute;e, point&eacute;e (par rapport &agrave; <code>laenge</code>, 1/4 par d&eacute;faut)</td></tr>
<tr><td><code>C&gt;D</code> <code>C&lt;D</code></td><td>rythme point&eacute; long&ndash;court, court&ndash;long</td></tr>
<tr><td><code>z</code> <code>z2</code> <code>Z</code></td><td>silence, silence double, pause d&rsquo;une mesure ; <code>x</code> est invisible</td></tr>
<tr><td><code>[CEG]2</code></td><td>accord</td></tr>
<tr><td><code>(3CDE</code></td><td>triolet (aussi <code>(5</code>, <code>(3:2:4</code>)</td></tr>
<tr><td><code>C-C</code></td><td>liaison de prolongation</td></tr>
<tr><td><code>(C D E)</code></td><td>liaison d&rsquo;expression</td></tr>
<tr><td><code>|</code> <code>||</code> <code>|]</code></td><td>barre de mesure, double barre, barre finale (ajout&eacute;e automatiquement &agrave; la fin s&rsquo;il n&rsquo;y a pas de barre)</td></tr>
<tr><td><code>|:</code> <code>:|</code> <code>|1</code> <code>:|2</code></td><td>reprise, premi&egrave;re et deuxi&egrave;me fois</td></tr>
<tr><td><code>"Am7"</code></td><td>symbole d&rsquo;accord avant la note</td></tr>
<tr><td><code>"^dolce"</code> <code>"_rit."</code></td><td>texte au-dessus ou au-dessous de la port&eacute;e</td></tr>
</table>
<p><b>Attention :</b> dans les notes, <code>B</code> et <code>H</code> sont tous deux le si. Le si b&eacute;mol s&rsquo;&eacute;crit <code>_B</code> (ou r&eacute;sulte de la tonalit&eacute;). Les alt&eacute;rations de la tonalit&eacute; ne sont pas r&eacute;p&eacute;t&eacute;es : en sol majeur, <code>F</code> est un fa di&egrave;se. Une alt&eacute;ration vaut jusqu&rsquo;&agrave; la fin de la mesure.</p>
<h3>Signes avant la note</h3>
<p><code>.C</code> staccato, <code>!staccatissimo!</code>, <code>!tenuto!</code>, <code>!&gt;!</code> accent, <code>!^!</code> marcato, <code>!fermata!</code> point d&rsquo;orgue, <code>!upbow!</code> pouss&eacute;, <code>!downbow!</code> tir&eacute;, <code>!+!</code> pizzicato de la main gauche, <code>!trill!</code>, <code>!mordent!</code>, <code>!pralltriller!</code>, <code>!turn!</code> gruppetto.</p>
<p>Nuances : <code>!pp! !p! !mp! !mf! !f! !ff! !sfz! !fp!</code>. Crescendo <code>!&lt;(! C D E !&lt;)! F</code>, decrescendo <code>!&gt;(! C D E !&gt;)! F</code> ; la fin se place avant la derni&egrave;re note.</p>
<h3>Symboles d&rsquo;accords</h3>
<p>Formes courantes : <code>C</code>, <code>Am</code>, <code>G7</code>, <code>Cmaj7</code>, <code>Dsus4</code>, <code>F#m7b5</code>, <code>C/E</code>, <code>N.C.</code> Avec <code>namen = deutsch</code> (par d&eacute;faut) les notes s&rsquo;appellent H (si) et B (si b&eacute;mol), avec <code>namen = englisch</code> B et B&#9837;, &agrave; la saisie et &agrave; l&rsquo;affichage. <code>Bb</code> est toujours le si b&eacute;mol.</p>
<h2>Paroles</h2>
<p><code>text = Fr&egrave;-re Jac-ques</code> : chaque syllabe est plac&eacute;e sous une note. <code>-</code> s&eacute;pare les syllabes, <code>_</code> prolonge la syllabe sur une note de plus, <code>*</code> saute une note, <code>~</code> r&eacute;unit des mots sur une note. Autres couplets : <code>text2</code>, <code>text3</code>.</p>
<h2>Gammes, accords et intervalles</h2>
<p>Au lieu de <code>noten</code>, ces commandes cr&eacute;ent les notes avec les bonnes alt&eacute;rations, par d&eacute;faut en rondes sans mesure (avec <code>laenge = 1/4</code> et <code>takt = 4/4</code> en noires dans des mesures). Plusieurs valeurs sont s&eacute;par&eacute;es par des virgules.</p>
<table border="1" cellpadding="3" style="border-collapse:collapse">
<tr><th>R&eacute;glage</th><th>Signification</th></tr>
<tr><td><code>tonleiter = G-Dur</code></td><td>gamme (<code>Dur</code> = majeur, <code>Moll</code> = mineur) ; aussi <code>a-Moll harmonisch</code>, <code>a-Moll melodisch</code>, <code>D dorisch</code>, <code>C-Dur pentatonisch</code>, <code>C chromatisch</code></td></tr>
<tr><td><code>akkord = C, Am, G7</code></td><td>accords de trois sons (majeur, <code>m</code>, <code>dim</code>, <code>aug</code>, <code>sus4</code>) et de quatre sons (<code>7</code>, <code>maj7</code>, <code>m7</code>, <code>dim7</code>, <code>m7b5</code>, <code>6</code> &hellip;)</td></tr>
<tr><td><code>umkehrung = 1</code></td><td>renversement : 0 &eacute;tat fondamental, 1, 2, 3 ; ou la basse dans le nom : <code>akkord = C/E</code></td></tr>
<tr><td><code>intervall = c1 g3</code></td><td>intervalle depuis do3 : <code>g3</code> tierce majeure, <code>k3</code> mineure, <code>r5</code> quinte juste, <code>&uuml;4</code> quarte augment&eacute;e, <code>v5</code> quinte diminu&eacute;e, vers le bas avec <code>ab</code></td></tr>
<tr><td><code>richtung = auf | ab | aufab</code></td><td>sens de la gamme et de l&rsquo;intervalle : montant, descendant, les deux</td></tr>
<tr><td><code>klang = zusammen | nacheinander</code></td><td>notes ensemble ou l&rsquo;une apr&egrave;s l&rsquo;autre</td></tr>
<tr><td><code>vorzeichnung = ja</code></td><td>alt&eacute;rations de la gamme &agrave; la cl&eacute; au lieu de devant les notes</td></tr>
</table>
<p>Avec des jeux de donn&eacute;es : <code>tonleiter = wahl({n}, C-Dur, G-Dur, D-Dur)</code> prend la premi&egrave;re entr&eacute;e pour n = 1, la deuxi&egrave;me pour n = 2, etc.</p>
<h2>Questions avec r&eacute;ponse</h2>
<p>Indiquez le plugin comme r&eacute;ponse de la sous-question (p. ex. <code>Musik1</code>). La solution se trouve dans la configuration ; les &eacute;l&egrave;ves ne la voient pas, m&ecirc;me dans le code source de la page. Pour la solution ou le retour, <code>[PIG Musik1 "loesung"]</code> affiche la partition compl&egrave;te.</p>
<table border="1" cellpadding="3" style="border-collapse:collapse">
<tr><th>R&eacute;glage</th><th>Signification</th></tr>
<tr><td><code>eingabe = noten</code></td><td>&eacute;crire des notes ; avec plusieurs voix <code>eingabe(links) = noten</code></td></tr>
<tr><td><code>eingabe = rhythmus</code></td><td>&eacute;crire seulement les dur&eacute;es et les silences, toutes les notes sont sur la ligne du milieu</td></tr>
<tr><td><code>eingabe = name</code></td><td>nommer les accords, intervalles, gammes ou notes (plusieurs s&eacute;par&eacute;s par des virgules)</td></tr>
<tr><td><code>eingabe = tonart</code></td><td>nommer la tonalit&eacute; de la partition</td></tr>
<tr><td><code>eingabe = akkorde</code></td><td>compl&eacute;ter les symboles d&rsquo;accords manquants</td></tr>
<tr><td><code>eingabe = fehler</code></td><td>trouver des notes volontairement fausses en les touchant</td></tr>
<tr><td><code>vorgabe = 1</code></td><td>nombre de notes donn&eacute;es (avec <code>akkorde</code> : de symboles d&rsquo;accords)</td></tr>
<tr><td><code>bewertung = &hellip;</code></td><td>ce qui compte : <code>tonhoehe</code> (hauteur), <code>oktave</code>, <code>vorzeichen</code> (alt&eacute;rations), <code>notenwert</code> (dur&eacute;e). Par d&eacute;faut pour <code>noten</code> : tout, pour les commandes courtes : hauteur et alt&eacute;rations</td></tr>
<tr><td><code>auswahl = G, C, D7</code></td><td>avec <code>akkorde</code> : liste de choix au lieu d&rsquo;un champ</td></tr>
<tr><td><code>fehler = 3, 6</code></td><td>rend fausses la 3e et la 6e note</td></tr>
<tr><td><code>teilpunkte = nein</code></td><td>seule une r&eacute;ponse enti&egrave;rement juste compte ; sinon des points par note</td></tr>
</table>
<ul>
<li>Sans <code>notenwert</code>, les dur&eacute;es et le nombre de notes sont donn&eacute;s ; avec <code>notenwert</code>, l&rsquo;&eacute;l&egrave;ve voit des mesures vides. Les triolets ne peuvent pas encore &ecirc;tre saisis.</li>
<li>Sans <code>oktave</code>, toute la r&eacute;ponse peut &ecirc;tre d&eacute;cal&eacute;e d&rsquo;octaves (sauf si des notes sont donn&eacute;es). Sans <code>vorzeichen</code>, fa di&egrave;se = sol b&eacute;mol.</li>
<li>Les notes oubli&eacute;es comptent comme manquantes, les suivantes restent justes. Chaque note en trop annule une note. La bonne hauteur avec une dur&eacute;e fausse donne une demi-note.</li>
<li>Les noms d&rsquo;accords sont accept&eacute;s sous toutes les formes courantes : <code>Am</code>, <code>a</code>, <code>a-Moll</code>, <code>Amin</code>. Le renversement ne compte que s&rsquo;il est indiqu&eacute;, ou toujours avec <code>bewertung = umkehrung</code>.</li>
</ul>
<p><b>Accords manquants :</b> mettez un point d&rsquo;interrogation devant les accords cherch&eacute;s : <code>"G" G2 B | "?D7" A2 F</code>. D&rsquo;autres r&eacute;ponses justes sont s&eacute;par&eacute;es par une barre verticale : <code>"?D7|D"</code>. Sans point d&rsquo;interrogation, tous les accords apr&egrave;s les premiers <code>vorgabe</code> sont cherch&eacute;s. Si la basse de <code>"?G/H"</code> manque ou est fausse, la moiti&eacute; est accord&eacute;e ; <code>"?G/H|G"</code> accepte les deux.</p>
<p><b>Notes fausses :</b> <code>noten</code> contient la version fausse, pr&eacute;c&eacute;d&eacute;e de la note juste : <code>C D !statt ^F!F G</code>, pour les accords <code>!statt [CEG]![CFG]</code>. Ou bien &eacute;crivez les notes justes (ou une commande courte) et <code>fehler = 3, 6</code> modifie la 3e et la 6e note ; le plugin choisit la note fausse, ou vous : <code>fehler = 3: _B</code>. Les silences ne comptent pas. Avec plusieurs voix : <code>fehler(links) = 2</code>. Chaque note marqu&eacute;e &agrave; tort annule une note trouv&eacute;e. La solution montre la version juste avec un cercle autour des notes corrig&eacute;es.</p>
<p><b>&Eacute;crire des notes :</b> choisissez la dur&eacute;e et l&rsquo;alt&eacute;ration dans la barre et touchez la port&eacute;e, ou utilisez le clavier de piano. Toucher une note la s&eacute;lectionne, la glisser ou &#9650;&#9660; la d&eacute;place, toucher entre deux notes en ins&egrave;re une. Au clavier : noms des notes, fl&egrave;ches, <code>#</code>, Suppr, <code>1</code>&ndash;<code>5</code> de la ronde &agrave; la double croche, Ctrl+Z.</p>
<h2>Son : &eacute;coute et dict&eacute;e</h2>
<table border="1" cellpadding="3" style="border-collapse:collapse">
<tr><th>R&eacute;glage</th><th>Signification</th></tr>
<tr><td><code>ton = ja</code></td><td>bouton pour &eacute;couter la partition. Dans une question, c&rsquo;est la version juste qui est jou&eacute;e : on obtient ainsi une dict&eacute;e.</td></tr>
<tr><td><code>ton = eingabe</code></td><td>l&rsquo;&eacute;l&egrave;ve peut &eacute;couter ses propres notes ; <code>ton = beides</code> pour les deux</td></tr>
<tr><td><code>notenbild = nein</code></td><td>&eacute;coute seule, sans notes (formation de l&rsquo;oreille), sans r&eacute;ponse ou avec <code>eingabe = name</code> ou <code>tonart</code></td></tr>
<tr><td><code>tempo = 1/4=80</code></td><td>tempo, aussi <code>Andante</code>, <code>Allegro</code> &hellip; ; par d&eacute;faut 96 noires par minute</td></tr>
<tr><td><code>vorzaehler = 1</code></td><td>nombre de mesures de clics avant le d&eacute;but ; 1 par d&eacute;faut pour une dict&eacute;e avec dur&eacute;es, <code>0</code> les d&eacute;sactive</td></tr>
<tr><td><code>anhoeren = 3</code></td><td>nombre d&rsquo;&eacute;coutes pr&eacute;vu. C&rsquo;est un rappel et non une limite s&ucirc;re : une nouvelle connexion remet le compteur &agrave; z&eacute;ro.</td></tr>
<tr><td><code>instrument = klavier</code></td><td><code>klavier</code> (piano), <code>orgel</code> (orgue), <code>floete</code> (fl&ucirc;te), <code>streicher</code> (cordes), <code>blech</code> (cuivres), <code>gitarre</code> (guitare), <code>klick</code> ; par voix <code>instrument(vc) = streicher</code></td></tr>
<tr><td><code>begleitung = nein</code></td><td>ne pas jouer les symboles d&rsquo;accords ; <code>begleitung = gitarre</code> choisit leur son</td></tr>
</table>
<pre>tonart = G-Dur
takt = 3/4
tempo = 1/4=80
noten = G2 A | B2 A | G3 |]
vorgabe = 1
ton = ja
eingabe = noten</pre>
<p>Avec <code>vorgabe = 1</code>, la premi&egrave;re note est donn&eacute;e et l&rsquo;&eacute;l&egrave;ve conna&icirc;t le son de d&eacute;part. Reprises, liaisons, staccato, nuances et crescendo s&rsquo;entendent. Les sons sont calcul&eacute;s et volontairement simples. Un exemple dure au plus 120 secondes ; <code>ausschnitt</code> le raccourcit.</p>
<h2>Plusieurs voix</h2>
<table border="1" cellpadding="3" style="border-collapse:collapse">
<tr><th>R&eacute;glage</th><th>Signification</th></tr>
<tr><td><code>system = klavier</code></td><td>piano : <code>noten(rechts) = &hellip;</code> (main droite), <code>noten(links) = &hellip;</code> (main gauche)</td></tr>
<tr><td><code>system = chor</code></td><td>ch&oelig;ur sur quatre port&eacute;es : <code>sopran</code>, <code>alt</code>, <code>tenor</code>, <code>bass</code> (en bref <code>s a t b</code>), paroles avec <code>text(sopran) = &hellip;</code></td></tr>
<tr><td><code>system = chor2</code></td><td>les m&ecirc;mes voix sur deux port&eacute;es</td></tr>
<tr><td><code>system = streicher</code></td><td>cordes : <code>vl1</code>, <code>vl2</code>, <code>va</code>, <code>vc</code>, <code>kb</code></td></tr>
<tr><td><code>system = orchester</code></td><td>orchestre : <code>fl</code>, <code>ob</code>, <code>kl</code>, <code>fg</code>, <code>hr</code>, <code>trp</code>, <code>pos</code>, <code>tb</code>, <code>pk</code>, <code>vl1</code>, <code>vl2</code>, <code>va</code>, <code>vc</code>, <code>kb</code> ; les voix sans notes sont omises, aussi avec <code>streicher</code>. Changer les noms avec <code>name(kl) = Clarinette</code></td></tr>
<tr><td><code>noten(fl) = &hellip;</code></td><td>votre propre formation avec des noms libres</td></tr>
<tr><td><code>name(fl) = Fl&ucirc;te</code></td><td>nom devant la port&eacute;e</td></tr>
<tr><td><code>transponiert(kl) = B</code></td><td>instrument transpositeur : <code>B</code> (si b&eacute;mol), <code>A</code> (la), <code>Es</code> (mi b&eacute;mol), <code>F</code> (fa), <code>G</code> (sol), <code>D</code> (r&eacute;) ; avec <code>,</code> une octave plus bas (clarinette basse <code>B,</code>), <code>C,</code> seulement une octave plus bas. &Eacute;crivez les notes telles que le musicien les lit ; <code>tonart</code> est la tonalit&eacute; r&eacute;elle, l&rsquo;armure de la voix en r&eacute;sulte.</td></tr>
<tr><td><code>schluessel(vc) = bass</code></td><td>cl&eacute; : <code>violin</code> (sol), <code>violin8</code> (sol, octave basse), <code>bass</code> (fa), <code>alt</code>, <code>tenor</code> (ut)</td></tr>
<tr><td><code>klammer(fl,ob) = gerade</code></td><td><code>akkolade</code> (accolade), <code>gerade</code> ou <code>chor</code> (crochet) de la premi&egrave;re &agrave; la deuxi&egrave;me voix</td></tr>
<tr><td><code>zeile(alt) = sopran</code></td><td>deux voix sur une port&eacute;e</td></tr>
<tr><td><code>hals(alt) = ab</code></td><td>hampes vers le haut (<code>auf</code>) ou vers le bas (<code>ab</code>)</td></tr>
<tr><td><code>oktave(links) = -1</code></td><td>lire les notes une octave plus bas</td></tr>
</table>
<h2>Importer depuis MuseScore et d&rsquo;autres programmes</h2>
<p>Le bouton &laquo; Importer &hellip; &raquo; du dialogue de configuration lit MusicXML (<code>.musicxml</code>, <code>.xml</code>, <code>.mxl</code>) et MIDI (<code>.mid</code>). Dans MuseScore : Fichier &gt; Exporter &gt; MusicXML. Choisissez ensuite les voix et les mesures ; le r&eacute;sultat est &eacute;crit comme texte dans la configuration et peut y &ecirc;tre modifi&eacute;. Le fichier n&rsquo;est lu que dans le navigateur.</p>
<ul>
<li>MusicXML transmet les notes, triolets, liaisons, articulations, nuances, symboles d&rsquo;accords, paroles, reprises et instruments transpositeurs. Les petites notes, la percussion et les changements de cl&eacute;, de tonalit&eacute; ou de mesure manquent ; le dialogue le signale.</li>
<li>MIDI ne contient pas de notation. Les dur&eacute;es et les alt&eacute;rations sont estim&eacute;es et doivent &ecirc;tre v&eacute;rifi&eacute;es. MusicXML est toujours pr&eacute;f&eacute;rable.</li>
<li><b>Droits d&rsquo;auteur :</b> importer une &oelig;uvre prot&eacute;g&eacute;e est aussi une reproduction. Une &oelig;uvre est libre lorsque ses auteurs sont morts depuis plus de 70 ans ; une &eacute;dition ou un arrangement moderne peut rester prot&eacute;g&eacute;.</li>
</ul>
<h2>R&eacute;glages</h2>
<table border="1" cellpadding="3" style="border-collapse:collapse">
<tr><th>R&eacute;glage</th><th>Signification</th></tr>
<tr><td><code>tonart = G-Dur</code></td><td>tonalit&eacute; ; aussi <code>e-Moll</code>, <code>B-Dur</code>, <code>F#m</code>, <code>D dorisch</code> &hellip;</td></tr>
<tr><td><code>takt = 3/4</code></td><td>mesure 4/4, 6/8 &hellip;, <code>C</code>, <code>C|</code>, <code>frei</code> (libre)</td></tr>
<tr><td><code>laenge = 1/4</code></td><td>dur&eacute;e d&rsquo;une note sans chiffre, 1/4 par d&eacute;faut</td></tr>
<tr><td><code>titel = Chanson</code></td><td>titre ; <code>komponist = &hellip;</code> se place &agrave; droite</td></tr>
<tr><td><code>takte = 4</code></td><td>nombre maximal de mesures par ligne</td></tr>
<tr><td><code>breite = 900</code></td><td>largeur de la feuille ; une valeur plus petite donne des notes plus grandes</td></tr>
<tr><td><code>taktnummern = ja</code></td><td>num&eacute;ro de mesure en d&eacute;but de ligne (une anacrouse est la mesure 0)</td></tr>
<tr><td><code>ausschnitt = 3-6</code></td><td>n&rsquo;afficher que ces mesures</td></tr>
<tr><td><code>namen = englisch</code></td><td>&eacute;criture des symboles d&rsquo;accords : <code>deutsch</code> ou <code>englisch</code></td></tr>
</table>
<h2>Image dans la question</h2>
<p><code>[PIG Musik1 ""]</code>, &agrave; demi-largeur <code>[PIG Musik1 "w50"]</code>, extrait <code>[PIG Musik1 "ausschnitt=1-4"]</code>. Le pourcentage se rapporte &agrave; toute la feuille, pour que les notes aient la m&ecirc;me taille dans toutes les images ; les pi&egrave;ces courtes s&rsquo;agrandissent p. ex. avec <code>breite = 450</code>. Chaque r&eacute;glage peut &ecirc;tre remplac&eacute; dans l&rsquo;image, plusieurs s&eacute;par&eacute;s par <code>;</code>. Sur un &eacute;cran &eacute;troit, la partition est remise en page. Pour &eacute;couter, le plugin doit &ecirc;tre ins&eacute;r&eacute; comme sous-question ou avec la balise PIT ; une image n&rsquo;a pas de son.</p>
<p>Les mesures de longueur incorrecte sont signal&eacute;es sous l&rsquo;aper&ccedil;u dans le dialogue de configuration.</p>
<p><small>Gravure : VexFlow (licence MIT), police musicale Bravura (SIL Open Font License).</small></p>
{% endraw %}
