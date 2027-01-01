# Musik – Noten schreiben, hören und bewerten
Mit dem Plugin **Musik** zeichnet LeTTo Notenblätter und spielt sie ab. Schüler schreiben Noten nach dem Gehör oder nach Angabe, benennen Akkorde, Intervalle und Tonarten, ergänzen Akkordsymbole und finden falsche Töne. Die Bewertung mit Teilpunkten macht der Server.

**Deutsch** · [English](en/index.md) · [Français](fr/index.md) · [Español](es/index.md)

siehe auch: [Plugins](../index.md)

![Melodiediktat: abspielen, Noten schreiben, eigene Noten prüfen](diktat.png)

Im Konfigurationsdialog steht links der Notentext, in der Mitte die Vorschau. Vorlagen und Einstellungen sind in der Leiste darüber, **Importieren …** liest MusicXML und MIDI.

![Konfigurationsdialog](konfiguration.png)

## Datenschutz und Lösungsschutz
Die Tonfolge eines Diktats steht verschlüsselt in der Adresse der Tondatei, der Server erzeugt den Klang beim Abspielen. Es wird nichts gespeichert und kein fremder Dienst verwendet. Importierte Dateien werden nur im Browser gelesen.

## Aufbau der Angabe

<!-- erzeugt aus der Hilfe des Plugins, nicht hier aendern -->
{% raw %}
<pre>titel = Lied
tonart = G-Dur
takt = 3/4
noten = "G" G2 B | "C" c2 A | "D7" F2 A | "G" G3 |]
text = Das Lied hat auch Ak-kor-de</pre>
<p>Jede Zeile (oder durch <code>;</code> getrennt) ist eine Einstellung. Zeilen ohne <code>=</code> nach <code>noten</code> oder <code>text</code> setzen diese fort. Kommentare beginnen mit <code>//</code> am Zeilenanfang oder nach einem Leerzeichen. Variablen der Frage werden mit <code>{name}</code> eingesetzt, z. B. <code>tonart = {t}-Dur</code>.</p>
<h2>Noten</h2>
<table border="1" cellpadding="3" style="border-collapse:collapse">
<tr><th>Schreibweise</th><th>Bedeutung</th></tr>
<tr><td><code>C D E F G A B</code></td><td>c1 bis h1; statt <code>B</code> geht auch <code>H</code></td></tr>
<tr><td><code>c d e</code>, <code>c'</code></td><td>c2, d2, e2 und c3</td></tr>
<tr><td><code>C,</code> <code>C,,</code></td><td>kleines c, gro&szlig;es C</td></tr>
<tr><td><code>^F</code> <code>_B</code> <code>=F</code></td><td>Kreuz, Be, Aufl&ouml;sungszeichen (doppelt <code>^^</code>, <code>__</code>)</td></tr>
<tr><td><code>C2</code> <code>C/</code> <code>C//</code> <code>C3/2</code></td><td>doppelt, halb, ein Viertel so lang, punktiert (bezogen auf <code>laenge</code>, Standard 1/4)</td></tr>
<tr><td><code>C&gt;D</code> <code>C&lt;D</code></td><td>punktierter Rhythmus lang&ndash;kurz, kurz&ndash;lang</td></tr>
<tr><td><code>z</code> <code>z2</code> <code>Z</code></td><td>Pause, doppelte Pause, Ganztaktpause; <code>x</code> ist unsichtbar</td></tr>
<tr><td><code>[CEG]2</code></td><td>Mehrklang</td></tr>
<tr><td><code>(3CDE</code></td><td>Triole (auch <code>(5</code>, <code>(3:2:4</code>)</td></tr>
<tr><td><code>C-C</code></td><td>Haltebogen</td></tr>
<tr><td><code>(C D E)</code></td><td>Bindebogen</td></tr>
<tr><td><code>|</code> <code>||</code> <code>|]</code></td><td>Taktstrich, Doppelstrich, Schlussstrich (am Ende automatisch, wenn kein Taktstrich steht)</td></tr>
<tr><td><code>|:</code> <code>:|</code> <code>|1</code> <code>:|2</code></td><td>Wiederholung, erste und zweite Endung</td></tr>
<tr><td><code>"Am7"</code></td><td>Akkordsymbol vor der Note</td></tr>
<tr><td><code>"^dolce"</code> <code>"_rit."</code></td><td>Text &uuml;ber bzw. unter der Zeile</td></tr>
</table>
<p><b>Achtung:</b> In den Noten sind <code>B</code> und <code>H</code> derselbe Ton h. Das deutsche b schreibt man <code>_B</code> (oder es ergibt sich aus der Tonart). Vorzeichen der Tonart werden nicht wiederholt: In G-Dur ist <code>F</code> ein fis. Ein Vorzeichen gilt wie &uuml;blich bis zum Taktende.</p>
<h3>Zeichen vor der Note</h3>
<p><code>.C</code> Staccato, <code>!staccatissimo!</code>, <code>!tenuto!</code>, <code>!&gt;!</code> Akzent, <code>!^!</code> Marcato, <code>!fermate!</code>, <code>!aufstrich!</code>, <code>!abstrich!</code>, <code>!+!</code> Pizzicato der linken Hand, <code>!triller!</code>, <code>!mordent!</code>, <code>!pralltriller!</code>, <code>!doppelschlag!</code>.</p>
<p>Dynamik: <code>!pp! !p! !mp! !mf! !f! !ff! !sfz! !fp!</code>. Crescendo <code>!&lt;(! C D E !&lt;)! F</code>, Decrescendo <code>!&gt;(! C D E !&gt;)! F</code>; das Ende steht vor der letzten Note.</p>
<h3>Akkordsymbole</h3>
<p>&Uuml;blich sind z. B. <code>C</code>, <code>Am</code>, <code>G7</code>, <code>Cmaj7</code>, <code>Dsus4</code>, <code>F#m7b5</code>, <code>C/E</code>, <code>N.C.</code> Mit <code>namen = deutsch</code> (Standard) hei&szlig;en die T&ouml;ne H und B, mit <code>namen = englisch</code> B und B&#9837;, in der Eingabe und in der Anzeige. <code>Bb</code> ist in beiden F&auml;llen das erniedrigte h. Auch <code>Fis</code>, <code>Es</code>, <code>As</code> sind erlaubt.</p>
<h2>Liedtext</h2>
<p><code>text = Gro-&szlig;er Gott, wir lo-ben dich</code>: Jede Silbe steht unter einer Note. <code>-</code> trennt Silben, <code>_</code> h&auml;lt die Silbe eine weitere Note, <code>*</code> l&auml;sst eine Note aus, <code>~</code> verbindet W&ouml;rter auf einer Note. Weitere Strophen: <code>text2</code>, <code>text3</code>.</p>
<h2>Tonleitern, Akkorde und Intervalle</h2>
<p>Statt <code>noten</code> erzeugen diese Kurzbefehle die Noten mit den richtigen Vorzeichen, ohne weitere Angaben als ganze Noten ohne Taktart (mit <code>laenge = 1/4</code> und <code>takt = 4/4</code> als Viertel in Takten). Mehrere Werte trennt ein Beistrich.</p>
<table border="1" cellpadding="3" style="border-collapse:collapse">
<tr><th>Einstellung</th><th>Bedeutung</th></tr>
<tr><td><code>tonleiter = G-Dur</code></td><td>auch <code>a-Moll harmonisch</code>, <code>a-Moll melodisch</code>, <code>D dorisch</code>, <code>C-Dur pentatonisch</code>, <code>C chromatisch</code></td></tr>
<tr><td><code>akkord = C, Am, G7</code></td><td>Dreikl&auml;nge (Dur, <code>m</code>, <code>dim</code>, <code>aug</code>, <code>sus4</code>) und Vierkl&auml;nge (<code>7</code>, <code>maj7</code>, <code>m7</code>, <code>dim7</code>, <code>m7b5</code>, <code>6</code> &hellip;)</td></tr>
<tr><td><code>umkehrung = 1</code></td><td>0 Grundstellung, 1, 2, 3; oder der Basston im Namen: <code>akkord = C/E</code></td></tr>
<tr><td><code>intervall = c1 gro&szlig;e Terz</code></td><td>kurz <code>c1 g3</code>, <code>fis k3</code>, <code>c r5</code>, <code>f &uuml;4</code>, <code>h v5</code>, abw&auml;rts mit <code>ab</code></td></tr>
<tr><td><code>richtung = auf | ab | aufab</code></td><td>Richtung von Tonleiter und Intervall</td></tr>
<tr><td><code>klang = zusammen | nacheinander</code></td><td>T&ouml;ne &uuml;bereinander oder hintereinander</td></tr>
<tr><td><code>vorzeichnung = ja</code></td><td>Vorzeichen der Tonleiter vorne in die Zeile statt zu den Noten</td></tr>
</table>
<p>Mit Datens&auml;tzen: <code>tonleiter = wahl({n}, C-Dur, G-Dur, D-Dur, F-Dur)</code> nimmt f&uuml;r n = 1 den ersten Eintrag, f&uuml;r n = 2 den zweiten usw.</p>
<h2>Aufgaben mit Eingabe</h2>
<p>Als Antwort der Teilfrage wird das Plugin eingetragen (z. B. <code>Musik1</code>). Die L&ouml;sung steht in der Konfiguration, die Sch&uuml;ler sehen sie nicht, auch nicht im Quelltext der Seite. F&uuml;r L&ouml;sungsweg oder Feedback zeigt <code>[PIG Musik1 "loesung"]</code> das vollst&auml;ndige Notenblatt.</p>
<table border="1" cellpadding="3" style="border-collapse:collapse">
<tr><th>Einstellung</th><th>Bedeutung</th></tr>
<tr><td><code>eingabe = noten</code></td><td>Noten schreiben; bei mehreren Stimmen <code>eingabe(links) = noten</code></td></tr>
<tr><td><code>eingabe = rhythmus</code></td><td>nur die Notenwerte und Pausen schreiben, alle Noten liegen auf der mittleren Linie</td></tr>
<tr><td><code>eingabe = name</code></td><td>die Akkorde, Intervalle, Tonleitern oder einzelnen Noten benennen (mehrere mit Beistrich)</td></tr>
<tr><td><code>eingabe = tonart</code></td><td>die Tonart des Notenblatts nennen</td></tr>
<tr><td><code>eingabe = akkorde</code></td><td>fehlende Akkordsymbole &uuml;ber den Noten erg&auml;nzen</td></tr>
<tr><td><code>eingabe = fehler</code></td><td>absichtlich falsche Noten durch Antippen finden</td></tr>
<tr><td><code>vorgabe = 1</code></td><td>so viele Noten (bei <code>akkorde</code>: Akkordsymbole) stehen schon da</td></tr>
<tr><td><code>bewertung = &hellip;</code></td><td><code>tonhoehe</code>, <code>oktave</code>, <code>vorzeichen</code>, <code>notenwert</code>. Standard bei <code>noten</code>: alle, bei den Kurzbefehlen: Tonh&ouml;he und Vorzeichen</td></tr>
<tr><td><code>auswahl = G, C, D7</code></td><td>bei <code>akkorde</code>: Auswahlliste statt Eingabefeld</td></tr>
<tr><td><code>fehler = 3, 6</code></td><td>verf&auml;lscht die 3. und 6. Note</td></tr>
<tr><td><code>teilpunkte = nein</code></td><td>nur ganz richtig z&auml;hlt; sonst gibt es Punkte je Note</td></tr>
</table>
<ul>
<li>Ohne <code>notenwert</code> sind Notenwerte und Anzahl vorgegeben, mit <code>notenwert</code> sieht der Sch&uuml;ler leere Takte. Triolen kann man noch nicht eingeben.</li>
<li>Ohne <code>oktave</code> darf die ganze Eingabe um Oktaven verschoben sein (nicht bei einer Vorgabe). Ohne <code>vorzeichen</code> gilt fis = ges.</li>
<li>Vergessene Noten z&auml;hlen als fehlend, die folgenden bleiben richtig. Jede Note zu viel zieht eine Note ab. Bei richtigem Ton mit falschem Notenwert gibt es die halbe Note.</li>
<li>Akkordnamen gelten in allen &uuml;blichen Schreibweisen: <code>Am</code>, <code>a</code>, <code>a-Moll</code>, <code>Amin</code>. Die Umkehrung z&auml;hlt nur, wenn sie angegeben ist, oder immer mit <code>bewertung = umkehrung</code>.</li>
</ul>
<p><b>Fehlende Akkorde:</b> Gesuchte Akkordsymbole bekommen ein Fragezeichen: <code>"G" G2 B | "?D7" A2 F</code>. Weitere richtige Antworten trennt ein senkrechter Strich: <code>"?D7|D"</code>. Ohne Fragezeichen sind alle Akkordsymbole nach den ersten <code>vorgabe</code> gesucht. Jeder Akkord z&auml;hlt gleich viel. Fehlt bei <code>"?G/H"</code> der Basston oder ist er falsch, gibt es die halbe L&uuml;cke; <code>"?G/H|G"</code> l&auml;sst beides gelten.</p>
<p><b>Falsche Noten:</b> In <code>noten</code> steht die falsche Fassung, davor die richtige Note: <code>C D !statt ^F!F G</code>, bei Mehrkl&auml;ngen <code>!statt [CEG]![CFG]</code>. Oder die Noten sind richtig geschrieben (oder mit einem Kurzbefehl erzeugt) und <code>fehler = 3, 6</code> verf&auml;lscht die 3. und 6. Note; den falschen Ton w&auml;hlt das Plugin oder <code>fehler = 3: _B</code>. Pausen z&auml;hlen nicht mit. Bei mehreren Stimmen: <code>fehler(links) = 2</code>. Jede zu Unrecht markierte Note hebt eine gefundene auf. Die L&ouml;sung zeigt die richtige Fassung mit einem Ring um die verbesserten Noten.</p>
<p><b>Noten schreiben:</b> Notenwert und Vorzeichen in der Leiste w&auml;hlen und in die Notenzeile tippen, oder die Klaviatur verwenden. Auf eine Note tippen w&auml;hlt sie, ziehen oder &#9650;&#9660; verschiebt sie, zwischen zwei Noten tippen f&uuml;gt ein. Mit der Tastatur: Notennamen, Pfeile, <code>#</code>, Entf, <code>1</code>&ndash;<code>5</code> f&uuml;r Ganze bis Sechzehntel, Strg+Z.</p>
<h2>Ton: Abspielen und Melodiediktat</h2>
<table border="1" cellpadding="3" style="border-collapse:collapse">
<tr><th>Einstellung</th><th>Bedeutung</th></tr>
<tr><td><code>ton = ja</code></td><td>Knopf zum Abspielen des Notenblatts. Bei einer Aufgabe klingt die richtige Fassung: So entsteht ein Diktat.</td></tr>
<tr><td><code>ton = eingabe</code></td><td>der Sch&uuml;ler kann seine eigenen Noten anh&ouml;ren; <code>ton = beides</code> f&uuml;r beides</td></tr>
<tr><td><code>notenbild = nein</code></td><td>nur h&ouml;ren, keine Noten zeigen (Geh&ouml;rbildung), ohne Eingabe oder mit <code>eingabe = name</code> bzw. <code>tonart</code></td></tr>
<tr><td><code>tempo = 1/4=80</code></td><td>Tempo, auch <code>Andante</code>, <code>Allegro</code> &hellip;; ohne Angabe 96 Viertel in der Minute</td></tr>
<tr><td><code>vorzaehler = 1</code></td><td>so viele Takte Klick vor dem Anfang; beim Diktat mit Notenwerten ist 1 der Standard, <code>0</code> schaltet ihn aus</td></tr>
<tr><td><code>anhoeren = 3</code></td><td>wie oft der Sch&uuml;ler abspielen soll. Das ist eine Erinnerung und kein sicherer Schutz: Neu anmelden setzt den Z&auml;hler zur&uuml;ck.</td></tr>
<tr><td><code>instrument = klavier</code></td><td><code>klavier</code>, <code>orgel</code>, <code>floete</code>, <code>streicher</code>, <code>blech</code>, <code>gitarre</code>, <code>klick</code>; je Stimme <code>instrument(vc) = streicher</code></td></tr>
<tr><td><code>begleitung = nein</code></td><td>die Akkordsymbole nicht mitspielen; <code>begleitung = gitarre</code> w&auml;hlt ihren Klang</td></tr>
</table>
<pre>tonart = G-Dur
takt = 3/4
tempo = 1/4=80
noten = G2 A | B2 A | G3 |]
vorgabe = 1
ton = ja
eingabe = noten</pre>
<p>Ist die erste Note mit <code>vorgabe = 1</code> gegeben, kennt der Sch&uuml;ler den Anfangston. Wiederholungen, Halteb&ouml;gen, Staccato, Dynamik und Crescendo sind zu h&ouml;ren. Die Kl&auml;nge werden berechnet und sind bewusst einfach. Ein H&ouml;rbeispiel dauert h&ouml;chstens 120 Sekunden; mit <code>ausschnitt</code> wird es k&uuml;rzer.</p>
<h2>Mehrere Stimmen</h2>
<table border="1" cellpadding="3" style="border-collapse:collapse">
<tr><th>Einstellung</th><th>Bedeutung</th></tr>
<tr><td><code>system = klavier</code></td><td><code>noten(rechts) = &hellip;</code>, <code>noten(links) = &hellip;</code></td></tr>
<tr><td><code>system = chor</code></td><td>vier Zeilen: <code>sopran</code>, <code>alt</code>, <code>tenor</code>, <code>bass</code> (kurz <code>s a t b</code>), Text mit <code>text(sopran) = &hellip;</code></td></tr>
<tr><td><code>system = chor2</code></td><td>dieselben Stimmen in zwei Zeilen</td></tr>
<tr><td><code>system = streicher</code></td><td><code>vl1</code>, <code>vl2</code>, <code>va</code>, <code>vc</code>, <code>kb</code></td></tr>
<tr><td><code>system = orchester</code></td><td><code>fl</code>, <code>ob</code>, <code>kl</code>, <code>fg</code>, <code>hr</code>, <code>trp</code>, <code>pos</code>, <code>tb</code>, <code>pk</code>, <code>vl1</code>, <code>vl2</code>, <code>va</code>, <code>vc</code>, <code>kb</code>; Stimmen ohne Noten entfallen, auch bei <code>streicher</code></td></tr>
<tr><td><code>noten(fl) = &hellip;</code></td><td>eigene Besetzung mit beliebigen Namen</td></tr>
<tr><td><code>name(fl) = Fl&ouml;te</code></td><td>Name vor der Notenzeile</td></tr>
<tr><td><code>transponiert(kl) = B</code></td><td>transponierendes Instrument: <code>B</code>, <code>A</code>, <code>Es</code>, <code>F</code>, <code>G</code>, <code>D</code>; mit <code>,</code> eine Oktave tiefer (Bassklarinette <code>B,</code>), <code>C,</code> nur eine Oktave tiefer. Die Noten werden so geschrieben, wie der Spieler sie liest; <code>tonart</code> ist die klingende Tonart, die Vorzeichnung der Stimme ergibt sich daraus.</td></tr>
<tr><td><code>schluessel(vc) = bass</code></td><td><code>violin</code>, <code>violin8</code>, <code>bass</code>, <code>alt</code>, <code>tenor</code></td></tr>
<tr><td><code>klammer(fl,ob) = gerade</code></td><td><code>akkolade</code>, <code>gerade</code> oder <code>chor</code> von der ersten bis zur zweiten Stimme</td></tr>
<tr><td><code>zeile(alt) = sopran</code></td><td>zwei Stimmen in einer Zeile</td></tr>
<tr><td><code>hals(alt) = ab</code></td><td>Notenh&auml;lse <code>auf</code> oder <code>ab</code></td></tr>
<tr><td><code>oktave(links) = -1</code></td><td>Noten tiefer lesen</td></tr>
</table>
<h2>Import aus MuseScore und anderen Programmen</h2>
<p>Der Knopf &bdquo;Importieren &hellip;&ldquo; im Konfigurationsdialog liest MusicXML (<code>.musicxml</code>, <code>.xml</code>, <code>.mxl</code>) und MIDI (<code>.mid</code>). In MuseScore: Datei &gt; Exportieren &gt; MusicXML. Danach w&auml;hlt man Stimmen und Takte; das Ergebnis steht als Text in der Konfiguration und kann dort ge&auml;ndert werden. Die Datei wird nur im Browser gelesen.</p>
<ul>
<li>MusicXML &uuml;bertr&auml;gt Noten, Triolen, B&ouml;gen, Artikulationen, Dynamik, Akkordsymbole, Liedtext, Wiederholungen und transponierende Instrumente. Vorschlagsnoten, Schlagzeug und Wechsel von Schl&uuml;ssel, Tonart oder Taktart fehlen; der Dialog weist darauf hin.</li>
<li>MIDI enth&auml;lt keine Notenschrift. Notenwerte und Vorzeichen werden gesch&auml;tzt und m&uuml;ssen gepr&uuml;ft werden. MusicXML ist immer besser.</li>
<li><b>Urheberrecht:</b> Auch der Import gesch&uuml;tzter Werke ist eine Vervielf&auml;ltigung. Frei sind Werke, deren Urheber seit mehr als 70 Jahren tot sind; eine moderne Ausgabe oder Bearbeitung kann trotzdem gesch&uuml;tzt sein.</li>
</ul>
<h2>Einstellungen</h2>
<table border="1" cellpadding="3" style="border-collapse:collapse">
<tr><th>Einstellung</th><th>Bedeutung</th></tr>
<tr><td><code>tonart = G-Dur</code></td><td>auch <code>e-Moll</code>, <code>B-Dur</code>, <code>F#m</code>, <code>D dorisch</code> &hellip;</td></tr>
<tr><td><code>takt = 3/4</code></td><td>4/4, 6/8 &hellip;, <code>C</code>, <code>C|</code>, <code>frei</code></td></tr>
<tr><td><code>laenge = 1/4</code></td><td>Notenwert ohne Zahl, Standard 1/4</td></tr>
<tr><td><code>titel = Lied</code></td><td>&Uuml;berschrift; <code>komponist = &hellip;</code> steht rechts</td></tr>
<tr><td><code>takte = 4</code></td><td>h&ouml;chstens so viele Takte je Zeile</td></tr>
<tr><td><code>breite = 900</code></td><td>Breite des Blattes; kleinere Werte ergeben gr&ouml;&szlig;ere Noten</td></tr>
<tr><td><code>taktnummern = ja</code></td><td>Taktnummer am Zeilenanfang (ein Auftakt ist Takt 0)</td></tr>
<tr><td><code>ausschnitt = 3-6</code></td><td>nur diese Takte zeigen</td></tr>
<tr><td><code>namen = englisch</code></td><td>Schreibweise der Akkordsymbole: <code>deutsch</code> oder <code>englisch</code></td></tr>
</table>
<h2>Bild in der Frage</h2>
<p><code>[PIG Musik1 ""]</code>, mit halber Breite <code>[PIG Musik1 "w50"]</code>, Ausschnitt <code>[PIG Musik1 "ausschnitt=1-4"]</code>. Die Prozente beziehen sich auf das ganze Blatt, damit die Noten in allen Bildern gleich gro&szlig; sind; kurze St&uuml;cke werden mit z. B. <code>breite = 450</code> gr&ouml;&szlig;er. Jede Einstellung kann im Bild &uuml;berschrieben werden, mehrere mit <code>;</code> getrennt. Auf schmalen Bildschirmen wird das Notenblatt neu umbrochen. Zum Anh&ouml;ren muss das Plugin als Teilfrage eingef&uuml;gt sein oder mit dem PIT-Tag; ein Bild hat keinen Ton.</p>
<p>Takte mit falscher L&auml;nge werden im Konfigurationsdialog unter der Vorschau gemeldet.</p>
<p><small>Notensatz: VexFlow (MIT-Lizenz), Notenzeichen Bravura (SIL Open Font License).</small></p>
{% endraw %}
