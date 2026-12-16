# Neuigkeiten

## Version 1.3 - 16.12.2026 (daily-1.3)
* **Bibliothek – Vorschau:** Pfeile neben **Prüfen** und **Ergebnisse** blättern zur vorherigen bzw. nächsten Frage
  des Ordners; die zuletzt angesehene Frage hat einen grauen Rahmen – siehe [Vorschau](../../Bibliothek/Fragen/index.md#vorschau)
* **Bibliothek – Editor:** Maximieren (ganzer Schirm und Vollbild, Knopf **Vollbild verlassen**), die ganze Linie unter
  dem Fragetext ändert dessen Höhe, Fragetyp als Symbol mit Tooltip links vom Namen, ohne ID – siehe
  [Editor](../../Bibliothek/Editor/index.md#maximieren)
* **Startseite/Gegenstand (Lehrer):** **Aktivitätskopie …** im **+**-Menü, Aktivitäten und Ordner per **Drag & Drop**
  sortieren und verschieben (in Ordner, in den übergeordneten Ordner, direkt ins Fach, mit **Rückgängig**) und mit dem
  Papierkorb **löschen** (#2641) – siehe [Aktivitäten anlegen, kopieren, verschieben und löschen](../../Tests/Schuljahr_neu/index.md#aktivitäten-anlegen-kopieren-verschieben-und-löschen-lehrer)
* **Dashboard:** die Spalte **Abgabe** zeigt die Stoppzeit der Aktivität statt des Datums – siehe
  [Dashboard](../../Schueler/Dashboard/index.md)
* **Gruppierung von Aktivitäten (#2638):** mit **Keine Gruppierung** wird eine Aktivität wieder aus ihrer Gruppe
  genommen – siehe [Info zur Gruppierung](../../Tests/Online-Tests/index.md#info-zur-gruppierung---gruppierung-von-aktivitäten)
* **Gemeinsamer Katalog mehrerer Lehrer:**
  * Gewichtung (#2637): ein Lehrer zählt nur mit Einträgen mit Gewichtung größer 0 und mit Gewichtung größer 0;
    Einträge mit Gewichtung 0 sind in der Leistungsübersicht und für Schüler ausgegraut („zählt nicht“) – siehe
    [Gewichtung der Lehrer](../../Beurteilungen/Katalog/index.md#gewichtung-der-lehrer)
  * Farben und Tooltips (#2639): 12 unterscheidbare Lehrerfarben in fester Reihenfolge, auch für Hausübungen und
    Rechenübungen; Tooltips mit Lehrer und Kürzel; CSV/Excel mit den Zeilen Gew2, Gew1 und Lehrer – siehe
    [Farbzuordnung pro Lehrer](../../Beurteilungen/Katalog/index.md#farbzuordnung-pro-lehrer) und
    [Export im gemeinsamen Katalog](../../Beurteilungen/Katalog/index.md#export-im-gemeinsamen-katalog)
* **Logout-Symbole** sind überall rot, auch „Schüler abmelden“ in den Ergebnissen und unter Konfiguration / Benutzer (#2640)
* **Fehlerhafte Einheit (EH) (#2617):** beim Durchrechnen im Editor steht die konkrete Ursache, zB. „Die Zieleinheit
  symbolfull,w30t ist fehlerhaft! Mehrere Angaben mit ; trennen, zB. symbolfull;w30t.“ – siehe
  [Ziel-Einheit](../../Berechnungen/ZielEinheit/index.md)

## Version 1.3 - 15.12.2026 (daily-1.3)
* **Abmeldung nach Inaktivität (#2630):** richtet sich nach dem `sessionTimeout` des Benutzers bzw. der Schule, die
  letzten 2 Minuten als Countdown; nach einem Rollenwechsel kein Logout mehr in „Mein Profil“
* **Bibliothek:** Datensätze werden vor dem Speichern bzw. „Durchrechnen“ neu erzeugt, wenn sich Zahlenbereich oder
  Einheit geändert haben (#2621); die Vorschau zeigt die Punkte der Frage statt der Summe der Teilfragen (#2576); die
  zuletzt geöffnete Frage einer Aktivität ist auch bei gruppierten Fragen markiert (#2613)
* **Bugfixes:** ein verschobener Ordner nimmt seinen Inhalt in die neue Lehrer-Klasse mit, Aktivitäten fehlen nicht mehr
  in Katalog und Klassenzimmeransicht (#2636); Beurteilungsschema mit fehlenden Positionen wird beim Start repariert (#2619)

## Version 1.3 - 12.12.2026 (daily-1.3)
* **Arbeitszeit verlängern (#2622):** während einer Aktivität mit Zeitbegrenzung in den Ergebnissen (Uhr-Symbol), die
  Schüler bekommen die neue Zeit ohne Neuladen – siehe [Symbolleiste](../../Tests/Test-Ergebnisse/index.md#symbolleiste)
* **Feedback an Schüler im Katalog (#2627):** Sprechblase neben dem Namen, der Schüler sieht das Feedback in seinen
  Beurteilungen – siehe [Feedback an den Schüler](../../Beurteilungen/Katalog/index.md#feedback-an-den-schüler)
* **Bugfixes:** Info-Meldungen verdecken die Toolbar nicht mehr (#2621); Ergebnisse der Vorschau beim Datensatzwechsel
  (#2631); Fokusüberwachung bei geänderter Frage während eines Tests (#2633); MathQuill/TeX beim Speichern der Lösung
  (#2632); Aktivitäten im Katalog über das ganze Jahr (#2628); Schülerbilder bei nicht begonnenen Aufgaben (#2623);
  hochgeladene Bilder sind für Schüler sichtbar (#2625)

## Version 1.3 - 14.12.2026 (daily-1.3)
* **Wsr-Plugin:** Dokumentation der Laplace-Variablen `sZges`, `sUR1`, `sIe`, `pUR1` und der Polynomlösung bei
  Vorausberechnung und Parser (#1516), siehe [Wsr](../../Plugins/Wsr/index.md#polynomlösung-bei-vorausberechnung-und-parser)

## Version 1.3 - 28.11.2026 (daily-1.3)
* **Schülereingaben in der Angabe weiterverwenden:** Angabetext, Formeln `{=...}` und Plugins (zB. ein Bodediagramm im
  Plot-Plugin) werden mit den Eingaben anderer Teilfragen neu berechnet – Button „Angabe mit meinen Eingaben aktualisieren“
  am Anfang der Teilfrage in der LeTTo-App (#1847), siehe [Schülereingaben in der Angabe weiterverwenden](../../Fragen/SchuelereingabenWeiterverwenden/index.md)
* **Folgefehler:** eine falsche Eingabe 0 wird jetzt ebenfalls weiterverwendet (eine leere Eingabe weiterhin nicht)
* **Bibliothek:** Datensätze mit den Namen Q0 bis Q100 sind nicht mehr erlaubt (für Teilfragen reserviert)
* **Schülereingaben:** Position des Buttons „Angabe mit meinen Eingaben aktualisieren“ per Tag `[INP]` bzw. `[INP Qx]`
  im Fragetext, siehe [Position des Buttons](../../Fragen/SchuelereingabenWeiterverwenden/index.md#position-des-buttons-tag-inp)
* **Plugin-Dialog (LeTTo-App):** Häkchen „Datensätze“ je Plugin – aus: beim Übernehmen werden für dieses Plugin keine
  Datensätze angelegt (zB. Wsr-Bauteile, die in Maxima berechnet werden), siehe [Definition von Plugins](../../Plugins/DefinitionvonPlugins/index.md#datensaetze-anlegen)

## Version 1.3 - 26.11.2026 (daily-1.3)
* **Ergebnisse – Beispielansicht:** neben der Tabelle eine Ansicht mit einer Kachel je Beispiel (Vorschaubild, Ergebnisse
  der Klasse als Balken und Zähler, Durchschnitt); Klick öffnet die Frage mit den Eingaben jedes Schülers und den
  richtigen Ergebnissen – siehe [Beispielansicht](../../Tests/Test-Ergebnisse/index.md#beispielansicht)
  * **Schüler auf ein Beispiel bringen:** alle Schüler mit offenem Versuch – bei Schülergruppen wahlweise nur bestimmte
    Gruppen – werden auf ein Beispiel gebracht und dort gehalten, bis der Lehrer freigibt
  * **Einzelansicht** je Schüler mit Blättern zum nächsten / vorigen Schüler
  * **Still auswerten:** noch nicht beurteilte Antworten werden nur für den Lehrer beurteilt (vorläufig, nicht
    gespeichert, der Schüler sieht nichts)
  * nicht gestartete Versuche ausblenden, Kachelgröße wie in der Bibliothek
* **Bibliothek:** der **+**-Knopf rechts unten legt auch Ordner an, im Kontextmenü heißt der Eintrag jetzt
  **Neu anlegen …** – siehe [Neue Frage](../../Bibliothek/Fragen/index.md#neue-frage)

## Version 1.3 - 25.11.2026 (daily-1.3)
* **Testmodus – Eingaben gehen nicht mehr verloren (#2592):** Nach dem Speichern bzw. beim Wechsel der Frage konnten bei
  großen Fragen bereits eingegebene Werte verschwinden und beim nächsten Speichern auch am Server überschrieben werden.
  Die App hält jetzt je Frage nur noch einen Stand, der Server lehnt veraltete Stände ab, die gespeicherte Eingaben
  löschen würden – siehe [Gesicherter Modus](../../Schueler/GesicherterModus/index.md#speichern-der-eingaben)
* **Gesicherter Modus:** der rote Knopf **i** zeigt die Hinweise ohne Fokusverlust (#2547), waagrechtes Scrollen mit
  Shift + Mausrad bzw. Touchpad (#2588) – siehe [Gesicherter Modus](../../Schueler/GesicherterModus/index.md)
* **Ergebnisse – Punkte eingeben (#2578):** Eingabemodus in der Ergebnistabelle, Punkte je Frage direkt eintragen, auch
  für Papiertests – siehe [Punkte eingeben](../../Tests/Test-Ergebnisse/index.md#punkte-eingeben)
* **Katalog – Alias-Name (#2471):** neue Spalte für Rufname oder Aussprache, für alle Lehrkräfte sichtbar, nie für
  Schüler – siehe [Alias-Name](../../Beurteilungen/Katalog/index.md#alias-name)
* **Bugfixes:**
  * Korrekturen aus einer ZIP-Datei werden nicht mehr doppelt angelegt (ZIP vom Mac), erneutes Hochladen ersetzt die
    Korrektur (#2518, #2551) – siehe [Korrekturen hochladen](../../Tests/Test-Ergebnisse/index.md#korrekturen-hochladen)
  * Zuordnungsfrage: richtige Zuordnungen bei mehrfach gleichem linken Text werden grün angezeigt (#2587) – siehe
    [Zuordnungsfrage](../../Fragen/Fragetypen/index.md#zuordnungsfrage)
  * Export eines Ordners aus dem eingebundenen Exchange liefert keine leere LTO-Datei mehr (#2591) – siehe
    [Ordner der Bibliothek](../../Bibliothek/Ordner/index.md#import--export--drucken)
  * Import-Dialog und andere Dialoge der alten Oberfläche scrollen wieder senkrecht (#2559)

## Version 1.3 - 10.11.2026 (Entwicklungsstand)
* **Lernmaterialien und Info-Seite für Schüler:** Der Menüpunkt „Beispiele“ heißt jetzt **Lernmaterialien** und erscheint
  nur, wenn es für den Schüler Übungsaufgaben gibt; auch Klassen allgemein gültiger Schuljahre, in denen der Schüler direkt
  Mitglied ist, zählen dazu. Allgemein gültige Schuljahre sind für Schüler nie das aktuelle Schuljahr. Sind Info-Seite und
  Lernmaterialien aktiv und hat der Schüler keine Inhalte im aktuellen Schuljahr, werden Dashboard und Startseite
  ausgeblendet. Die mitgelieferte Info-Seite erklärt das Selbstlernen und gibt es in allen 5 Sprachen – siehe
  [Lernmaterialien](../../Schueler/Lernmaterialien/index.md) und [Info-Seite](../../Schueler/Info-Seite/index.md)
* **Beurteilungsschema:** Prüfung vor dem Speichern mit Prüfbericht (Ampel), Notenskala als Balken, Beispielrechnung
  „Was wäre wenn?“ mit Rechenweg, Vorlagen, Hilfetexte zu jedem Feld, Zuordnung globaler Definitionen bei Import/Kopie,
  eindeutiges Default-Schema, Markierungen (-1 %) nie aus einem Prozentwert; im Admin-Modus „Schemen prüfen“ und
  Schutz verwendeter globaler Definitionen – siehe [Beurteilungskonfiguration](../../Konfiguration/Beurteilung/index.md)
* **Katalog:** ohne Schülerauswahl werden alle Schüler angezeigt, die Auswahl gilt auch für die Testergebnisse –
  siehe [Anzeigekonfiguration](../../Beurteilungen/Katalog/Anzeigekonfiguration/index.md#klassen-und-schüler)
* **Untis-Import:** Login-Name neuer Schüler wählbar (vorname.nachname oder Sokrates-ID) – siehe
  [Untis-Import](../../admin/untis-import/index.md#schüler-und-zusatzdaten)
* **Plugins:** Design und Prüfen-Buttons der App für das Plugin-JavaScript (`window.LeTTo`, `plugintools.js`) – siehe
  [JavaScript-Schnittstelle](../../Plugins/JavaScript-Schnittstelle/index.md)
* **Einstellung BIBLIOTHEK_NEU:** je Schule wählbar, ob „Aktivität/Fragen bearbeiten“ und das Bearbeiten einer Frage aus
  den Ergebnissen in die Bibliothek neu oder in die alte Oberfläche führen – siehe
  [LeTTo Environment](../../Administration/Docker/LeTToEnvironment/index.md#app-konfiguration)
* **Bugfixes Aktivitäten und Ergebnisse:**
  * keine leere Seite mehr bei „Eigene Eingaben ansehen“; nach der Abgabe Status aller Fragen bei Aktivitäten mit
    Prüfen, Lösungen erst nach dem Ende (#2562, #2344) – siehe [Aktivität starten](../../Schueler/AktivitaetStart/index.md#nach-der-abgabe)
  * abgegebene Versuche werden nicht wieder bearbeitbar, kein doppelter Start (#2500, #2544)
  * gleiche Beispielnummern bei Lehrer und Schüler, Ergebnisspalten in der Reihenfolge der Aktivität, Gruppieren
    speichert einen zusammenhängenden Block, Hinweis „Reihenfolge kontrollieren“ (#2543) – siehe
    [Fragen der Aktivität](../../Bibliothek/Aktivitaeten/index.md#hinweis-reihenfolge-kontrollieren)
  * Sortierung der Ergebnisliste bleibt beim Polling und wird gemerkt (#2569) – siehe
    [Test-Ergebnisse](../../Tests/Test-Ergebnisse/index.md#sortierung)
  * Stopp-Knopf mit drei Zuständen (läuft / Bereich offen / beendet) (#2548) – siehe
    [Aktivität beenden](../../Tests/Test-Ergebnisse/index.md#aktivität-beenden)
  * Start-/Stoppzeit im Aktivitäts-Dialog wieder sichtbar und änderbar (#2573) – siehe
    [Online-Aktivität](../../Beurteilungen/Katalog/OnlineAktivitaet/index.md#zeitbegrenzung)
  * Reihenfolge der Aktivitäten bleibt erhalten (#2565)
* **Bugfixes Verwaltung und alte Oberfläche:**
  * Benutzer-Dialog öffnet den richtigen Benutzer, Login und Nachname Pflicht, Löschen im Dialog, richtige Tooltips
    (#2567, #2574) – siehe [Benutzer bearbeiten](../../Konfiguration/Benutzer/Dialoge/Benutzer-bearbeiten/index.md)
  * Fragensuche: richtige Meldung bei Suche nur nach dem Autor (#1386)
  * Beispielsammlung merkt den zuletzt gewählten Ordner/Test (#2575)
  * Verbindungsfehler zu Fremdservern (Exchange) werden in main in `/opt/letto/log/fremdserver.log` und im Docker-Log protokolliert (#2557)

## Stable - Rev 7044 - Version 1.3 - Oktober 2026
* [Update von Version 1.2 auf 1.3](../../Administration/Updaterev70xx/index.md)
* Hilfe Maxima-Feld
* Bugfixes
* Neue Docker-Container-Struktur (siehe [Update rev70xx](../../Administration/Updaterev70xx/index.md))
* Verwaltungs-Bereich für die LeTTo-App
* Plugin-Konfiguration Umstellung auf Javascript
* Pluginverwaltung im Setup-Service
* Userstatistik im Setup-Service
* System-Status im Setup-Service: Verlauf der letzten 30 Tage in der MongoDB, Tagesauswahl, Sessions pro Schule, Docker-Container in Gruppen (siehe [System-Status](../../Administration/Setup-Service/System-Status/index.md))

## Stable - Rev 6893 - Version 1.2 - Juli 2026
* Bugfixes
* LeTTo-App: User-Konfiguration 
* Performance-Verbesserungen im Parser
* verbesserter sicherer Prüfungsmodus
* Schnittstelle für externe Plugins fertig definiert

## Stable - Rev 6754 - 8.10.2025
* Integration der LeTTo-App in den Setup-Service
* Bugfixes
* Konfigurationsmöglichkeit für den Fingerprint

## Stable - Rev 6746 - 13.9.2025
* Bugfixes
* Linux-Container auf Letztversionen aktualisiert
* Import von Moodle-XML-Dateien mit Bildern verbessert
* Datensicherung von MongoDB und RedisDB integriert
* Fingerprint Bugfixes
* Backup Email angepasst

## Stable - Rev 6730 - 5.7.2025
* MathJax3 in Questionservice
* Bugfixes #2066, #1932, #2124, #2129
* Docker-Container aktualisiert
* Rundungsfehler bei Genauigkeit a0 behoben
* Logfilearchiv für Lettoserver definiert
* Überarbeiteter Scorer bei symbolischen Ergebnissen
* pvremove, pvinsert, pvinserlast
* debug-Variable in der [Fragevorschau](../../Fragen/Fragen-Vorschau/index.md#debug-ansicht-mit-debug-variablen) 
* Speicherüberlauf bei Maxima-Berechnungen behoben
* Einheiten Bit und Byte mit deren Vielfachen k,M,G,T,P
* Korrekte Verarbeitung von komplexem Logarithmus und Potenzen
* Korrektur beim Mustervergleich in der Zieleinheit
* Browser-Fingerprint für die Verhinderung von Mehrfachanmeldungen
* Login-Logging in MongoDB
* asynchornes Speichern von Fragen
* RDP-Druck im Edit-Service

## Stable - Rev 6669/6670 - 13.2.2025
* Definition der Größe und Art des Eingabefeldes der Schülerantwort bei Mehrfachberechnungsfragen über die [Zieleinheit](../../Berechnungen/ZielEinheit/index.md#parameter-für-die-größe-und-art-des-eingabefeldes-bei-berechneten-teilfragen-einer-mehrfachberechnungsfrage)
* Base-Container auf Letztversionen aktualisiert
* MathJax 3
* Toleranz mit Testvektoren bei booleschen(boolschen) Teilfragen [Testvektoren](../../Fragen/Korrektur/index.md#korrektur-von-symbolischen-ausdrücken-mit-testvektoren)
* Funktionen curveinterpol und curvepv für globale und importierte Tabellen [Berechnungen](../../Berechnungen/index.md#funktionen-für-importierte-tabellen)
* Healthcheck Timout verlängert
* Redis-Datenbank 
* Mongo-Datenbank
* Bugfixes
* Euro-Symbol
* Latex-Parser für LeTTo-app
* Login-Logging in Mongo-DB
* Korrektur von Vektoren und Mengen [Zieleinheit Vektoren-Mengen](../../Berechnungen/ZielEinheit/index.md#parameter-für-den-ergebnisvergleich-von-vektoren-und-mengen-bei-der-schülereingabe)

## Stable - Rev6544 10.12.2024
* verschiedenste Bugfixes - siehe https://project.letto.at/projects/letto/work_packages
* pom für alle Services angepasst
* Setup-Service überarbeitet
* globale und importierte Tabellen aus CSV-Dateien [CSV-Dateien importiert](../../Fragen/BeispielsammlungEditieren/csv-tabellen_importieren/index.md)
* CPU-Trend überarbeitet
* REST-Ping-Check im Setup überarbeitet
* Pi-Bug behoben
* Einheit Log und Grad überarbeitet
* Unique Vektoren als Datensatz wie zB uV3:1-5 siehe auch [Datensatz definieren](../../Berechnungen/Datensätzedefinieren/index.md#definition-der-werte)
* AI-Integration
* Testdruck in der neuen Edit-Oberfläche
* Bugfix-Bildsortierung
* Wiki umgestellt auf doc.letto.at
* AD-Login überarbeitet
* Server-Token für Schul-Schul-Datenverbindung eingeführt
* PLugintester für die Entwicklung eigener Plugins 
* Pluginuhr Demoplugin
* download-Service mit Apache und php integriert
* Export-Service für Beispiel-Export und Import in der neuen Edit-Oberfläche
* neue Edit-Oberfläche überarbeitet und als Standard integriert