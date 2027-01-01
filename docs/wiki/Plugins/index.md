# Plugins
### Plugin
#### Allgemeines:
* Plugins sind kleine Unterprogramme, welche in allen Fragetypen verwendet werden können und Graphiken, Texte und Berechnungen automatisch generieren können.
* Die Definition eines Plugins erfolgt über einen Definitionsstring und dem Plugin-Typ. zB. erzeugt der Pluginstring "R+C" der Plugins "WSR" eine Serienschaltung von einem Widerstand und einem Kondensator
* Die genaue Definition wie der Plugin-String eingegeben werden muss ist in der Hilfe des jeweiligen Plugins ersichtlich
* aktuell sind in LeTTo folgende Plugins realisiert:
  * [Gsr](Gsr/index.md): zeichnet elektrische Schaltungen und liefert auch die Maxima-Berechnung dazu - siehe [Video](https://youtu.be/TIG0KI59k6I)
  * [Wsr](Wsr/index.md): zeichnet lineare elektrische Schaltungen und liefert auch die Maxima-Berechnung dazu  - siehe [Video](https://youtu.be/YL-T-61QUh4)
  * [Dsr](Dsr/index.md): zeichnet lineare Drehstromschaltungen und liefert auch die Maxima-Berechnung dazu  - siehe [Video](https://youtu.be/Z62GKTSbKDA)
  * [Elektronik](../Fragen/Elektronik/index.md): zeichnet und berechnet Schaltungen mit OPV, Transistor und FET
  * [Wsr1, Gsr1, Dsr1, Elektronik1, Zp1](Schaltungen-Browser/index.md): die Schaltungs-Plugins mit Darstellung im Browser, Layout-Befehlen, Eingaben im Bode- und Zeigerdiagramm und Zeitverlauf (Gsr1)
  * [Zp](/notimplemented/index.md): zeichnet eine elektrische Schaltung als Zweipol auf den Bildschirm. Dieses Plugin ist nur aus Kompatibilitätsgründen  vorhanden. Es sollte statt dessen nur mehr "Wsr" verwendet werden.
  * [SourceCode](CodeCheck/index.md): automatische Bewertung von Sourcecode(aktuell nur Java), für neue Java-Aufgaben besser das Plugin [Java](Java/index.md)
  * [Graph](Graph/index.md): zeichnet ein Zeitsignal in ein virtuelles Oszilloskop  - siehe [Video](https://youtu.be/O7dSg1LACq8)
  * [DigiGraph](DigiGraph/index.md): zeichnet digitale Signale in ein virtuelles Oszilloskop 
  * [Plot](Plot/index.md): zeichnet Funktionsgraphen  - siehe [Video](https://youtu.be/s0ju5sV31yU)
  * [EasyPlot](EasyPlot/index.md): zeichnet Funktionsgraphen wie Plot, aber im Browser - zoomen und verschieben möglich
  * [Oszi](Oszi/index.md): bedienbares Oszilloskop mit 2 oder 4 Kanälen, Messungen, Cursor, Mathematik und FFT, auch im Design TDS224; Schüler stellen das Gerät ein oder lesen Werte ab
  * [Avr](Avr/index.md): Mikrocontroller (Arduino, ATmega, ATtiny) in C/C++ programmieren und an einer simulierten Schaltung testen, mit automatischer Bewertung von Programm, Stil und Schaltplan
  * [Java](Java/index.md): Java-Programme mit mehreren Dateien schreiben, in LeTTo starten und testen; Bewertung mit Ausgabe- und Methodentests, JUnit, Regeln und Stil
  * [Sql](Sql/index.md): SQL-Aufgaben für MySQL mit eigener Datenbank zum Ausprobieren, Bewertung an mehreren Testdatenbanken; ER-Diagramme aus einem Dump oder von Schülern gezeichnet
  * [Musik](Musik/index.md): zeichnet Notenblätter und spielt sie ab; Schüler schreiben Noten (auch als Melodie- und Rhythmusdiktat), benennen Akkorde und Intervalle, ergänzen Akkordsymbole und finden falsche Töne; Import aus MusicXML und MIDI
  * [Chemie](Chemie/index.md): Formeln, Reaktionsgleichungen, Periodensystem, Atommodell, Moleküle (auch räumlich), Kristallgitter und Gefahrensymbole anzeigen und von Schülern eingeben lassen
  * [Geo](Geo/index.md): Landkarten der Welt, der Kontinente, der Staaten und von Österreich (Bundesländer, Bezirke) mit wählbaren Ebenen, thematische Karten zu Einwohnern und Amtssprachen, stumme Karten zum Zuordnen mit Maus oder Finger
  * [Logic](Logic/index.md): logische Schaltungen aus Ausdrücken oder Netzliste mit Wahrheitstabelle, KV-Diagramm, Zeitdiagramm, Zustandsdiagramm und Logikanalysator; Schülereingaben und grafischer Editor
  * [Vect](Vect/index.md): zeichnet Vektoren mit Maßstab je Einheit im kartesischen Koordinatensystem, im Browser zoom- und verschiebbar
  * [Freihand](Freihand/index.md): Stellt für den Schüler ein Zeichenfenster zur Verfügung, in dem der Schüler Freihand zeichnen kann
  * [MultiMeter](MultiMeter/index.md): einfache Multimeter für die Anzeige von elektrischen Größen und interaktive Schülereingaben  - siehe [Video](https://youtu.be/FYuSCteWRQc)
* Sobald ein Plugin definiert ist, kann über die rechte Maustaste im Fragetext-Editor auf die verfügbaren Plugin-Textmodule zugegriffen werden.
<br>![350px-ClipCapIt-210124-094149.PNG](350px-ClipCapIt-210124-094149.PNG)
Folgende Module stehen zur Verfügung:
* Angabe: Hier wird aus dem Plugin ein Angabetext automatisch generiert und in den Text eingefügt. Dieser Text ändert sich nicht, falls am Plugin-String etwas geändert wird, muss also nach einer Plugin-String-Änderung neu eingefügt werden.
* Graphik: Hiermit  wird ein Graphig Tag in eckigen Klammern [PIG ... ](PIG ... ) im Fragetext eingefügt. Die Berechnung der Graphik erfolgt dann zur Laufzeit und wird deshalb individuell für jeden Schüler mit seinen Datensätzen berechnet. Der PIG-Tag kann je nach Plugin auch Parameter enthalten welcher zur Konfiguration der Graphik verwendet werden können. Diese Parameter sind vom Plugin abhängig und werden deshalb in der Plugin-Hilfe des Plugins beschrieben. Die Paramter des PIG-Tags können im Fragetext ganz normal verändert werden. 

Ein Anführungszeichen " muss im Definitionsstring mit einem Backslash verblockt werden.
<pre> [PIG Plugin2 "text(2,2,tex=&#92;"&#92;alpha&#92;")"/](PIG Plugin2 "text(2,2,tex=&#92;"&#92;alpha&#92;")"/) </pre>
* Im [Maxima-Feld](../Fragen/BeispielsammlungEditieren/index.md#maxima-feld) kann mit der rechten Maustaste auf das Berechnungsmodul eines Plugins zugegriffen werden, falls das Plugin eine Maxima-Berechung ausgeben kann.

####  Plugin-Entwicklung 

* **Plugin entwickeln und veröffentlichen:** [Überblick](plugin-entwickeln/index.md) mit [Schnellstart](plugin-entwickeln/schnellstart/index.md), [Plugin-Paket](plugin-entwickeln/plugin-paket/index.md), [Veröffentlichen im Plugin-Katalog](plugin-entwickeln/veroeffentlichen/index.md), [Sicherheitsregeln](plugin-entwickeln/sicherheitsregeln/index.md) und [Beispielen](plugin-entwickeln/beispiele/index.md)
* Als Vorlage für eigene Plugins steht das Referenz-Plugin (Java) mit einem Demo-Plugin einer einfachen Uhr auf GitHub zur Verfügung: https://github.com/LeTTo-GmbH/plugin-demo-java
  * Dokumentation: [Referenz-Plugin (Java)](referenz-plugin-java/index.md)
  * [Eigenes Plugin erstellen](referenz-plugin-java/eigenes-plugin/index.md): Schritt-für-Schritt-Anleitung aus dem Demoprojekt
  * [Architektur](referenz-plugin-java/architektur/index.md): Aufbau des Services und Ablauf zwischen LeTTo-Server und Plugin
  * [Plugin-API](referenz-plugin-java/plugin-api/index.md): Methoden, die ein Plugin überschreibt (`BasePlugin`)
  * [JavaScript-Schnittstelle](JavaScript-Schnittstelle/index.md): Aufruf des Plugin-JavaScripts im Browser, Rückgabe der Eingabe, Design und Prüfen-Buttons der App (`window.LeTTo`, Ereignis `letto-umgebung`) und die Hilfsfunktionen `lettoUmgebung`, `lettoDunkel`, `lettoPruefen` in `plugintools.js`
* Für Plugins in Python steht das Referenz-Plugin (Python) mit dem Demo-Plugin UhrPy zur Verfügung: https://github.com/LeTTo-GmbH/plugin-demo-python
  * Es ist eine Portierung des Java-Plugins mit derselben REST-Schnittstelle (FastAPI), das Docker-Image gibt es auf [Docker Hub](https://hub.docker.com/r/lettohub/letto-plugin-demopython).
  * Dokumentation: [Referenz-Plugin (Python)](referenz-plugin-python/index.md)
  * [Eigenes Plugin in Python erstellen](referenz-plugin-python/eigenes-plugin/index.md)
  * [REST-Schnittstelle (Python)](referenz-plugin-python/rest-schnittstelle/index.md): alle Endpunkte mit den Unterschieden zur Java-Version
* Die Kommunikation erfolgt über eine REST-Schnittstelle, siehe [REST-Schnittstelle](referenz-plugin-java/rest-schnittstelle/index.md)
  * ApiController: die eigentliche Plugin-Schnittstelle zwischen LeTTo und Plugin (nur aus dem Docker-Netzwerk erreichbar)
  * ApiExternOpenController: offene Endpoints für Ajax und allgemeine Informationen (von extern erreichbar)
  * ConfigHttpController: Konfigurationsdialog des Plugins, wenn er über ein iframe in LeTTo eingebunden wird (von extern erreichbar)
  * InfoController: Ping, Version und Service-Informationen für Health-Check etc.
  * Die Datentransfer-Klassen der REST-Schnittstelle sind unter [DTOs und Enums](referenz-plugin-java/dtos/index.md) beschrieben.
  * Am eigenen Server liefert jedes installierte Plugin seine Swagger-Doku unter https://servername/&lt;endpoint&gt;/swagger-ui.html und die JavaDoc unter https://servername/&lt;endpoint&gt;/open/javadoc/index.html
* Das Plugin muss am eigenen LeTTo-Server der Schule wo es genutzt werden soll über das Setup-Service [https://servername/config](https://name/config) registriert werden und eingebunden sein.
  * Die Doku für die Endpoints des Setup-Services liegt ebenfalls als Swagger-Doku vor (https://build.letto.at/config/swagger-ui/index.html) 
  * Für die Registratur eines Plugins benötigt man den Endpoint /config/auth/user/registerplugin aus dem config-controller
  * Das Referenz-Plugin registriert sich beim Start automatisch, siehe [Build und Deployment](referenz-plugin-java/build-deployment/index.md#registrierung-am-letto-server)
* Um selbst entwickelte Plugins testen zu können kann der Plugintester(https://servername/plugintester)  verwendet werden, welcher über das Setup-Service (https://servername/config) installiert werden kann.

[Plugins](index.md)

