# Musik – write, hear and grade music
With the **Musik** plugin LeTTo draws sheet music and plays it. Students write notes by ear or from instructions, name chords, intervals and keys, fill in chord symbols and find wrong notes. The server grades with partial points.

[Deutsch](../index.md) · **English** · [Français](../fr/index.md) · [Español](../es/index.md)

see also: [Plugins](../../index.md)

![Melodic dictation: play, write notes, check your own notes](../diktat.png)

In the configuration dialog the notes are on the left as text, the preview is in the middle. Templates and settings are in the toolbar above, **Import …** reads MusicXML and MIDI.

![Configuration dialog](../konfiguration.png)

## Data protection and protection of the solution
The notes of a dictation are encrypted in the address of the sound file; the server creates the sound during playback. Nothing is stored and no external service is used. Imported files are only read in the browser.

## Structure of the configuration

<!-- erzeugt aus der Hilfe des Plugins, nicht hier aendern -->
{% raw %}
<pre>titel = Song
tonart = G major
takt = 3/4
noten = "G" G2 B | "C" c2 A | "D7" F2 A | "G" G3 |]
text = This is a song with some chords</pre>
<p>Each line (or part separated by <code>;</code>) is one setting. Lines without <code>=</code> after <code>noten</code> or <code>text</code> continue them. Comments start with <code>//</code> at the beginning of a line or after a space. Question variables are inserted with <code>{name}</code>, e.g. <code>tonart = {t} major</code>.</p>
<h2>Notes</h2>
<table border="1" cellpadding="3" style="border-collapse:collapse">
<tr><th>Notation</th><th>Meaning</th></tr>
<tr><td><code>C D E F G A B</code></td><td>C4 to B4; <code>H</code> can be used instead of <code>B</code></td></tr>
<tr><td><code>c d e</code>, <code>c'</code></td><td>C5, D5, E5 and C6</td></tr>
<tr><td><code>C,</code> <code>C,,</code></td><td>C3, C2</td></tr>
<tr><td><code>^F</code> <code>_B</code> <code>=F</code></td><td>sharp, flat, natural (double <code>^^</code>, <code>__</code>)</td></tr>
<tr><td><code>C2</code> <code>C/</code> <code>C//</code> <code>C3/2</code></td><td>twice, half, a quarter of the length, dotted (relative to <code>laenge</code>, default 1/4)</td></tr>
<tr><td><code>C&gt;D</code> <code>C&lt;D</code></td><td>dotted rhythm long&ndash;short, short&ndash;long</td></tr>
<tr><td><code>z</code> <code>z2</code> <code>Z</code></td><td>rest, double rest, whole-bar rest; <code>x</code> is invisible</td></tr>
<tr><td><code>[CEG]2</code></td><td>chord</td></tr>
<tr><td><code>(3CDE</code></td><td>triplet (also <code>(5</code>, <code>(3:2:4</code>)</td></tr>
<tr><td><code>C-C</code></td><td>tie</td></tr>
<tr><td><code>(C D E)</code></td><td>slur</td></tr>
<tr><td><code>|</code> <code>||</code> <code>|]</code></td><td>bar line, double bar line, final bar line (added automatically at the end if there is no bar line)</td></tr>
<tr><td><code>|:</code> <code>:|</code> <code>|1</code> <code>:|2</code></td><td>repeat, first and second ending</td></tr>
<tr><td><code>"Am7"</code></td><td>chord symbol before the note</td></tr>
<tr><td><code>"^dolce"</code> <code>"_rit."</code></td><td>text above or below the staff</td></tr>
</table>
<p><b>Note:</b> In the notes <code>B</code> and <code>H</code> are both the English B. B flat is written <code>_B</code> (or results from the key). Accidentals of the key are not repeated: in G major <code>F</code> is an F sharp. As usual, an accidental is valid until the end of the bar.</p>
<h3>Signs before the note</h3>
<p><code>.C</code> staccato, <code>!staccatissimo!</code>, <code>!tenuto!</code>, <code>!&gt;!</code> accent, <code>!^!</code> marcato, <code>!fermata!</code>, <code>!upbow!</code>, <code>!downbow!</code>, <code>!+!</code> left-hand pizzicato, <code>!trill!</code>, <code>!mordent!</code>, <code>!pralltriller!</code>, <code>!turn!</code>.</p>
<p>Dynamics: <code>!pp! !p! !mp! !mf! !f! !ff! !sfz! !fp!</code>. Crescendo <code>!&lt;(! C D E !&lt;)! F</code>, decrescendo <code>!&gt;(! C D E !&gt;)! F</code>; the end is placed before the last note.</p>
<h3>Chord symbols</h3>
<p>Common forms are <code>C</code>, <code>Am</code>, <code>G7</code>, <code>Cmaj7</code>, <code>Dsus4</code>, <code>F#m7b5</code>, <code>C/E</code>, <code>N.C.</code> With <code>namen = deutsch</code> (default) the notes are called H and B, with <code>namen = englisch</code> B and B&#9837;, both in the input and on the sheet. <code>Bb</code> is always B flat.</p>
<h2>Lyrics</h2>
<p><code>text = A-ma-zing grace</code>: each syllable is placed below a note. <code>-</code> separates syllables, <code>_</code> holds the syllable for another note, <code>*</code> skips a note, <code>~</code> joins words on one note. Further verses: <code>text2</code>, <code>text3</code>.</p>
<h2>Scales, chords and intervals</h2>
<p>Instead of <code>noten</code> these short commands create the notes with the correct accidentals, by default as whole notes without a time signature (with <code>laenge = 1/4</code> and <code>takt = 4/4</code> as quarter notes in bars). Separate several values with commas.</p>
<table border="1" cellpadding="3" style="border-collapse:collapse">
<tr><th>Setting</th><th>Meaning</th></tr>
<tr><td><code>tonleiter = G major</code></td><td>scale; also <code>A minor harmonic</code>, <code>A minor melodic</code>, <code>D dorian</code>, <code>C major pentatonic</code>, <code>C chromatic</code></td></tr>
<tr><td><code>akkord = C, Am, G7</code></td><td>triads (major, <code>m</code>, <code>dim</code>, <code>aug</code>, <code>sus4</code>) and seventh chords (<code>7</code>, <code>maj7</code>, <code>m7</code>, <code>dim7</code>, <code>m7b5</code>, <code>6</code> &hellip;)</td></tr>
<tr><td><code>umkehrung = 1</code></td><td>inversion: 0 root position, 1, 2, 3; or the bass note in the name: <code>akkord = C/E</code></td></tr>
<tr><td><code>intervall = c1 major third</code></td><td>short <code>c1 g3</code> (major), <code>fis k3</code> (minor), <code>c r5</code> (perfect), <code>f &uuml;4</code> (augmented), <code>h v5</code> (diminished), downwards with <code>ab</code>; c1 is C4</td></tr>
<tr><td><code>richtung = auf | ab | aufab</code></td><td>direction of scale and interval: up, down, up and down</td></tr>
<tr><td><code>klang = zusammen | nacheinander</code></td><td>notes together or one after the other</td></tr>
<tr><td><code>vorzeichnung = ja</code></td><td>accidentals of the scale as key signature instead of next to the notes</td></tr>
</table>
<p>With datasets: <code>tonleiter = wahl({n}, C major, G major, D major)</code> takes the first entry for n = 1, the second for n = 2 and so on.</p>
<h2>Questions with input</h2>
<p>Enter the plugin as the answer of the subquestion (e.g. <code>Musik1</code>). The solution is in the configuration; students do not see it, not even in the source code of the page. For the solution or feedback, <code>[PIG Musik1 "loesung"]</code> shows the complete sheet.</p>
<table border="1" cellpadding="3" style="border-collapse:collapse">
<tr><th>Setting</th><th>Meaning</th></tr>
<tr><td><code>eingabe = noten</code></td><td>write notes; with several voices <code>eingabe(links) = noten</code></td></tr>
<tr><td><code>eingabe = rhythmus</code></td><td>write only note values and rests, all notes are on the middle line</td></tr>
<tr><td><code>eingabe = name</code></td><td>name the chords, intervals, scales or single notes (several separated by commas)</td></tr>
<tr><td><code>eingabe = tonart</code></td><td>name the key of the sheet</td></tr>
<tr><td><code>eingabe = akkorde</code></td><td>fill in missing chord symbols above the notes</td></tr>
<tr><td><code>eingabe = fehler</code></td><td>find deliberately wrong notes by tapping them</td></tr>
<tr><td><code>vorgabe = 1</code></td><td>this many notes (with <code>akkorde</code>: chord symbols) are given</td></tr>
<tr><td><code>bewertung = &hellip;</code></td><td>what counts: <code>tonhoehe</code> (pitch), <code>oktave</code> (octave), <code>vorzeichen</code> (accidentals), <code>notenwert</code> (note value). Default for <code>noten</code>: all, for the short commands: pitch and accidentals</td></tr>
<tr><td><code>auswahl = G, C, D7</code></td><td>with <code>akkorde</code>: selection list instead of an input field</td></tr>
<tr><td><code>fehler = 3, 6</code></td><td>makes the 3rd and 6th note wrong</td></tr>
<tr><td><code>teilpunkte = nein</code></td><td>only a completely correct answer counts; otherwise points are given per note</td></tr>
</table>
<ul>
<li>Without <code>notenwert</code> the note values and the number of notes are given, with <code>notenwert</code> the student sees empty bars. Triplets cannot be entered yet.</li>
<li>Without <code>oktave</code> the whole input may be shifted by octaves (not if notes are given). Without <code>vorzeichen</code> F sharp = G flat.</li>
<li>Forgotten notes count as missing, the following ones remain correct. Each extra note cancels one note. The right pitch with the wrong note value gives half a note.</li>
<li>Chord names are accepted in all common forms: <code>Am</code>, <code>a</code>, <code>A minor</code>, <code>Amin</code>. The inversion only counts if it is stated, or always with <code>bewertung = umkehrung</code>.</li>
</ul>
<p><b>Missing chords:</b> Put a question mark before the chords to be found: <code>"G" G2 B | "?D7" A2 F</code>. Separate further correct answers with a vertical bar: <code>"?D7|D"</code>. Without question marks all chord symbols after the first <code>vorgabe</code> are asked for. If the bass note of <code>"?G/H"</code> is missing or wrong, half the gap is awarded; <code>"?G/H|G"</code> accepts both.</p>
<p><b>Wrong notes:</b> <code>noten</code> contains the wrong version, preceded by the correct note: <code>C D !statt ^F!F G</code>, for chords <code>!statt [CEG]![CFG]</code>. Or write the notes correctly (or use a short command) and <code>fehler = 3, 6</code> changes the 3rd and 6th note; the plugin chooses the wrong note, or you do: <code>fehler = 3: _B</code>. Rests are not counted. With several voices: <code>fehler(links) = 2</code>. Each note marked wrongly cancels one that was found. The solution shows the correct version with a ring around the corrected notes.</p>
<p><b>Writing notes:</b> Choose note value and accidental in the toolbar and tap on the staff, or use the keyboard below. Tapping a note selects it, dragging or &#9650;&#9660; moves it, tapping between two notes inserts one. With the computer keyboard: note names, arrows, <code>#</code>, Delete, <code>1</code>&ndash;<code>5</code> for whole to sixteenth notes, Ctrl+Z.</p>
<h2>Sound: playback and dictation</h2>
<table border="1" cellpadding="3" style="border-collapse:collapse">
<tr><th>Setting</th><th>Meaning</th></tr>
<tr><td><code>ton = ja</code></td><td>button to play the sheet. In a question the correct version is played, which makes it a dictation.</td></tr>
<tr><td><code>ton = eingabe</code></td><td>students can listen to their own notes; <code>ton = beides</code> for both</td></tr>
<tr><td><code>notenbild = nein</code></td><td>listening only, no notes are shown (ear training), without input or with <code>eingabe = name</code> or <code>tonart</code></td></tr>
<tr><td><code>tempo = 1/4=80</code></td><td>tempo, also <code>Andante</code>, <code>Allegro</code> &hellip;; default 96 quarter notes per minute</td></tr>
<tr><td><code>vorzaehler = 1</code></td><td>this many bars of clicks before the start; 1 is the default for dictation with note values, <code>0</code> switches it off</td></tr>
<tr><td><code>anhoeren = 3</code></td><td>how often students should play it. This is a reminder, not a secure limit: logging in again resets the counter.</td></tr>
<tr><td><code>instrument = klavier</code></td><td><code>klavier</code> (piano), <code>orgel</code> (organ), <code>floete</code> (flute), <code>streicher</code> (strings), <code>blech</code> (brass), <code>gitarre</code> (guitar), <code>klick</code>; per voice <code>instrument(vc) = streicher</code></td></tr>
<tr><td><code>begleitung = nein</code></td><td>do not play the chord symbols; <code>begleitung = gitarre</code> selects their sound</td></tr>
</table>
<pre>tonart = G major
takt = 3/4
tempo = 1/4=80
noten = G2 A | B2 A | G3 |]
vorgabe = 1
ton = ja
eingabe = noten</pre>
<p>With <code>vorgabe = 1</code> the first note is given, so students know the starting pitch. Repeats, ties, staccato, dynamics and crescendo are audible. The sounds are calculated and deliberately simple. An example lasts at most 120 seconds; <code>ausschnitt</code> makes it shorter.</p>
<h2>Several voices</h2>
<table border="1" cellpadding="3" style="border-collapse:collapse">
<tr><th>Setting</th><th>Meaning</th></tr>
<tr><td><code>system = klavier</code></td><td>piano: <code>noten(rechts) = &hellip;</code> (right hand), <code>noten(links) = &hellip;</code> (left hand)</td></tr>
<tr><td><code>system = chor</code></td><td>choir on four staves: <code>sopran</code>, <code>alt</code>, <code>tenor</code>, <code>bass</code> (short <code>s a t b</code>), lyrics with <code>text(sopran) = &hellip;</code></td></tr>
<tr><td><code>system = chor2</code></td><td>the same voices on two staves</td></tr>
<tr><td><code>system = streicher</code></td><td>strings: <code>vl1</code>, <code>vl2</code>, <code>va</code>, <code>vc</code>, <code>kb</code></td></tr>
<tr><td><code>system = orchester</code></td><td>orchestra: <code>fl</code>, <code>ob</code>, <code>kl</code>, <code>fg</code>, <code>hr</code>, <code>trp</code>, <code>pos</code>, <code>tb</code>, <code>pk</code>, <code>vl1</code>, <code>vl2</code>, <code>va</code>, <code>vc</code>, <code>kb</code>; voices without notes are omitted, also with <code>streicher</code>. Change the names with <code>name(kl) = Clarinet</code></td></tr>
<tr><td><code>noten(fl) = &hellip;</code></td><td>your own ensemble with any names</td></tr>
<tr><td><code>name(fl) = Flute</code></td><td>name in front of the staff</td></tr>
<tr><td><code>transponiert(kl) = B</code></td><td>transposing instrument: <code>B</code> (B flat), <code>A</code>, <code>Es</code> (E flat), <code>F</code>, <code>G</code>, <code>D</code>; with <code>,</code> an octave lower (bass clarinet <code>B,</code>), <code>C,</code> only an octave lower. Write the notes as the player reads them; <code>tonart</code> is the sounding key, from which the key signature of the voice follows.</td></tr>
<tr><td><code>schluessel(vc) = bass</code></td><td>clef: <code>violin</code> (treble), <code>violin8</code> (treble, octave lower), <code>bass</code>, <code>alt</code>, <code>tenor</code></td></tr>
<tr><td><code>klammer(fl,ob) = gerade</code></td><td>brace <code>akkolade</code> or bracket <code>gerade</code>, <code>chor</code> from the first to the second voice</td></tr>
<tr><td><code>zeile(alt) = sopran</code></td><td>two voices on one staff</td></tr>
<tr><td><code>hals(alt) = ab</code></td><td>stems up (<code>auf</code>) or down (<code>ab</code>)</td></tr>
<tr><td><code>oktave(links) = -1</code></td><td>read the notes an octave lower</td></tr>
</table>
<h2>Import from MuseScore and other programs</h2>
<p>The button &ldquo;Import &hellip;&rdquo; in the configuration dialog reads MusicXML (<code>.musicxml</code>, <code>.xml</code>, <code>.mxl</code>) and MIDI (<code>.mid</code>). In MuseScore: File &gt; Export &gt; MusicXML. Then choose voices and bars; the result is written into the configuration as text and can be changed there. The file is only read in the browser.</p>
<ul>
<li>MusicXML transfers notes, triplets, slurs, articulations, dynamics, chord symbols, lyrics, repeats and transposing instruments. Grace notes, percussion and changes of clef, key or time signature are missing; the dialog points this out.</li>
<li>MIDI contains no notation. Note values and accidentals are estimated and must be checked. MusicXML is always better.</li>
<li><b>Copyright:</b> Importing protected works is also a reproduction. Works are free when their authors have been dead for more than 70 years; a modern edition or arrangement may still be protected.</li>
</ul>
<h2>Settings</h2>
<table border="1" cellpadding="3" style="border-collapse:collapse">
<tr><th>Setting</th><th>Meaning</th></tr>
<tr><td><code>tonart = G major</code></td><td>key; also <code>E minor</code>, <code>Bb major</code>, <code>F#m</code>, <code>D dorian</code> &hellip;</td></tr>
<tr><td><code>takt = 3/4</code></td><td>time signature 4/4, 6/8 &hellip;, <code>C</code>, <code>C|</code>, <code>frei</code> (none)</td></tr>
<tr><td><code>laenge = 1/4</code></td><td>value of a note without a number, default 1/4</td></tr>
<tr><td><code>titel = Song</code></td><td>heading; <code>komponist = &hellip;</code> is placed on the right</td></tr>
<tr><td><code>takte = 4</code></td><td>at most this many bars per line</td></tr>
<tr><td><code>breite = 900</code></td><td>width of the sheet; smaller values give larger notes</td></tr>
<tr><td><code>taktnummern = ja</code></td><td>bar number at the beginning of the line (a pickup is bar 0)</td></tr>
<tr><td><code>ausschnitt = 3-6</code></td><td>show only these bars</td></tr>
<tr><td><code>namen = englisch</code></td><td>spelling of chord symbols: <code>deutsch</code> or <code>englisch</code></td></tr>
</table>
<h2>Image in the question</h2>
<p><code>[PIG Musik1 ""]</code>, with half the width <code>[PIG Musik1 "w50"]</code>, excerpt <code>[PIG Musik1 "ausschnitt=1-4"]</code>. The percentage refers to the whole sheet so that the notes have the same size in all images; short pieces become larger with e.g. <code>breite = 450</code>. Every setting can be overridden in the image, separated by <code>;</code>. On narrow screens the sheet is laid out again. For listening, the plugin must be inserted as a subquestion or with the PIT tag; an image has no sound.</p>
<p>Bars of the wrong length are reported below the preview in the configuration dialog.</p>
<p><small>Music engraving: VexFlow (MIT licence), music font Bravura (SIL Open Font License).</small></p>
{% endraw %}
