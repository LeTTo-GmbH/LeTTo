# Avr – Mikrocontroller programmieren und simulieren
Mit dem Plugin **Avr** schreiben Schüler Programme in C oder C++ für AVR-Mikrocontroller (Arduino Uno, Mega, Nano, einzelne
ATmega und ATtiny), übersetzen sie mit avr-gcc und probieren sie an einer simulierten Schaltung aus: LEDs, Taster, Anzeigen,
Motoren, Wandler und viele weitere Bausteine. Oszilloskop, Logikanalysator und serieller Monitor sind eingebaut.
Nach der Abgabe wird das Programm am Server nochmals übersetzt, simuliert und bewertet.

siehe auch: [Plugins](../index.md), [Oszi](../Oszi/index.md) zur Bedienung des Oszilloskops, [Logic](../Logic/index.md)

![Programm, Schaltung und Oszilloskop](simulation.png)

Schüler können die Schaltung auch selbst zeichnen. Bewertet wird dabei die Verbindung der Bauteile, nicht die Lage im Plan.

![Schaltplaneditor](schaltplaneditor.png)

Im Konfigurationsdialog steht links die Aufgabe als Text, in der Mitte die Vorschau. **Lösung prüfen** bewertet die eigene
Musterlösung genau so, wie später die Abgaben bewertet werden.

![Konfigurationsdialog](konfiguration.png)

## Voraussetzung am Server
Das Plugin läuft in einem eigenen Dienst (`letto-pluginavr`, Image `lettohub/letto-service-plugin-avr`). Er wird im Setup unter
*Services aktualisieren* → *Service installieren* eingerichtet und gehört nicht zu den automatisch installierten Diensten, weil das
Image mit Compiler rund 2 GB groß ist. Nach der ersten Installation `letto-question` und `letto-edit` neu starten, damit
das neue Plugin erkannt wird. Speicher und Rechenzeit begrenzen `PLUGINAVR_MEMORY_LIMIT` (2G) und `PLUGINAVR_CPUS` (2.0).

<!-- hilfe -->
{% raw %}
Avr ist eine Aufgabe zur Mikrocontroller-Programmierung: Die Schüler schreiben ein Programm in C/C++ für einen AVR-Controller
(Arduino Mega, Uno, Nano oder einzelne ATmega/ATtiny), übersetzen es mit avr-gcc und probieren es an einer simulierten Schaltung
aus. Bewertet wird das Verhalten an den Pins und Bauteilen, auf Wunsch auch einzelne Funktionen (Unit-Tests), der Programmierstil
und eine selbst gezeichnete Schaltung.

## Bedienung

- **Übersetzen** prüft das Programm. Ein Klick auf eine Fehlermeldung springt zur Zeile.
- **Starten** (Strg+Eingabe) übersetzt und simuliert. Die Geschwindigkeit lässt sich von Echtzeit bis 1:10000 wählen.
- **Tests** rechnet die sichtbaren Tests im Browser.
- Taster mit der Maus drücken (mit Strg-Taste bleiben sie gedrückt), Schalter anklicken, Potentiometer und Quellen mit der Maus ziehen, Drehgeber mit den Pfeilen oder dem Mausrad drehen.
- Unter der Schaltung lassen sich **Serieller Monitor**, **Oszilloskop**, **Logikanalysator** und **Laufzeiten** (Dauer der Interruptroutinen, CPU-Last) einblenden.
- Grau hinterlegte Zeilen und Dateien mit Schloss sind vorgegeben und lassen sich nicht ändern.

## Aufbau der Aufgabe

Oben stehen die Einstellungen, danach folgen Abschnitte, die mit `=== name ===` beginnen.

```
mcu=mega2560
stil=main

=== schaltung ===
LED1 = led(PB7)
T1 = taster(PE4)

=== datei main.c ===
#include <avr/io.h>

int main(void)
{
    while (1)
    {
    }
}

=== loesung main.c ===
#include <avr/io.h>

int main(void)
{
    DDRB |= (1 << DDB7);
    PORTE |= (1 << PORTE4);
    while (1)
    {
        if (PINE & (1 << PINE4)) PORTB &= ~(1 << PORTB7);
        else PORTB |= (1 << PORTB7);
    }
}

=== test Taster | punkte=2 | sichtbar ===
100ms: T1 = 1
pruefe wert(LED1) == 0 @ 90ms : "Ohne Taste ist die LED aus"
pruefe wert(LED1) == 1 @ 150ms : "Mit Taste leuchtet die LED"
```

### Einstellungen

| Einstellung | Bedeutung |
|---|---|
| `mcu=` | `mega2560`, `uno`, `nano`, `atmega328p`, `atmega168p`, `atmega2560`, `atmega32u4`, `atmega644p`, `atmega1284p`, `attiny85` |
| `stil=` | `arduino` (setup und loop, Arduino-Bibliothek) oder `main` (eigenes main, nur avr-libc) |
| `takt=16MHz`, `vcc=5V` | Taktfrequenz und Versorgungsspannung |
| `kompilieren=nein` | kein Übersetzen vor der Abgabe |
| `simulieren=nein` | keine Simulation vor der Abgabe |
| `testen=nein` | sichtbare Tests vor der Abgabe nicht ausführbar |
| `oszi=nein`, `monitor=nein` | Messgeräte bzw. seriellen Monitor ausblenden |
| `neue_dateien=ja` | Schüler dürfen eigene Dateien anlegen |
| `verboten=delay,digitalWrite` | diese Namen dürfen im Programm nicht vorkommen |
| `schaltung=zeichnen` | die Schüler zeichnen die Schaltung selbst; `ergaenzen` gibt den Abschnitt `schaltung` als Anfang vor |
| `bauteile=led, r, taster` | Bauteile, die beim Zeichnen zur Auswahl stehen (ohne Angabe alle) |

### Abschnitte

| Abschnitt | Inhalt |
|---|---|
| `schaltung` | Bauteile und Verbindungen, siehe unten |
| `loesungsschaltung` | richtige Schaltung, wenn die Schüler selbst zeichnen |
| `datei NAME` | Datei, die die Schüler bearbeiten; mit `\| gesperrt` nur lesbar, mit `\| versteckt` unsichtbar |
| `loesung NAME` | Musterlösung zu dieser Datei |
| `test NAME` | Test an der Schaltung, Zusätze: `punkte=2`, `sichtbar`, `kuer` (Zusatzpunkte), `alles` (nur ganz richtig zählt), `dauer=2s` |
| `unittest NAME` | Test einzelner Funktionen, Zusätze: `punkte`, `sichtbar`, `kuer` |
| `stil` | Regeln für den Programmierstil |
| `punkte` | Punkte für `kompilieren`, `stil` und `schaltung` |
| `hinweis` | Text unter der Aufgabe |

Variablen der Frage werden in Einstellungen, Schaltung und Tests als `{name}` und im Programm als `{{name}}` eingesetzt.

### Lückenprogramme

Enthält eine Datei Bereiche zwischen `// <<<` und `// >>>`, können die Schüler nur dort schreiben. Die Texte hinter den Zeichen sind frei:

```
ISR(TIMER1_COMPA_vect)
{
// <<< LED umschalten
// >>>
}
```

## Schaltung

Je Zeile ein Bauteil: `Name = typ(Anschlüsse, Einstellungen)`. Anschlüsse werden der Reihe nach oder mit Namen angegeben. Als
Verbindung dient ein Netzname: ein Pin (`PB7`, am Arduino auch `D13` oder `A0`), `GND`, `VCC`, `3V3` oder ein eigener Name.
Gleiche Namen sind verbunden. `PA0..PA7` steht für acht Pins. Über **Schaltung zeichnen** lässt sich derselbe Plan mit der Maus bearbeiten;
die Position steht dann als `@x,y` hinter dem Bauteil. Ohne Position werden die Bauteile automatisch angeordnet.

```
P1 = poti(PF0)
TP = rc(PB5, UA, r=10k, c=1uF)
LCD = lcd(RS=PH5, E=PH6, D4=PG5, D5=PE3, D6=PH3, D7=PH4)
TERM = terminal(UART0, 9600)
```

### Ausgabe

| Typ | Bauteil | Anschlüsse (mit Vorgabe) | Einstellungen |
|---|---|---|---|
| `led` | LED | A, K=GND | `farbe=rot` Farbe (rot, gelb, gruen, blau, weiss); `rv=330Ohm` Vorwiderstand (0 = keiner eingebaut) |
| `summer` | Summer | P, M=GND |  |
| `ledbalken` | LED-Balken 8-fach | D0..D7, K=GND | `farbe=rot` Farbe (rot, gelb, gruen, blau, weiss); `rv=330Ohm` Vorwiderstände |
| `ledmatrix` | LED-Matrix 8x8 | Z0..Z7, S0..S7 | `rv=220Ohm` Vorwiderstände der Zeilen |
| `seg7` | 7-Segment-Anzeige | A, B, C, D, E, F, G, DP, K1=GND | `stellen=1` Anzahl der Stellen; `typ=kathode` gemeinsame (kathode, anode); `rv=330Ohm` Vorwiderstände |
| `bcdanzeige` | BCD-Anzeige mit Chip-Select | S0, S1, S2, D0, D1, D2, D3 | `stellen=7` Anzahl der Stellen |
| `lcd` | LCD 16x2 | RS, RW=GND, E, D0..D7 | `spalten=16` Spalten; `zeilen=2` Zeilen |
| `motor` | Gleichstrommotor | P, M=GND | `u=12V` Nennspannung; `n=3000` Nenndrehzahl in U/min; `tau=50ms` Anlaufzeitkonstante; `r=60Ohm` Wicklungswiderstand |
| `servo` | Servo | PWM | `min=1ms` Impulsdauer bei 0 Grad; `max=2ms` Impulsdauer bei 180 Grad |

### Eingabe

| Typ | Bauteil | Anschlüsse (mit Vorgabe) | Einstellungen |
|---|---|---|---|
| `taster` | Taster | A, B=GND | `prellen=0s` Prelldauer |
| `schalter` | Schalter | A, B=GND | `ein=0` Anfangsstellung (0 offen, 1 geschlossen); `prellen=0s` Prelldauer |
| `wechsler` | Umschalter | A, H=VCC, L=GND | `ein=0` Anfangsstellung (1 = an H) |
| `poti` | Potentiometer | S, H=VCC, L=GND | `stellung=50%` Anfangsstellung; `r=10kOhm` Widerstand |
| `quelle` | Signalquelle | OUT, M=GND | `form=dc` Kurvenform (dc, sinus, rechteck, dreieck, saegezahn); `u=2.5V` Gleichspannung bzw. Mittelwert; `amp=2V` Amplitude; `f=50Hz` Frequenz; `ri=100Ohm` Innenwiderstand |
| `lcdtasten` | Tasten am LCD-Shield | OUT, H=VCC, L=GND |  |
| `tastatur` | Tastenmatrix 4x4 | Z1, Z2, Z3, Z4, S1, S2, S3, S4 | `tasten=123A456B789C*0#D` Beschriftung zeilenweise; `prellen=0s` Prelldauer |
| `drehgeber` | Inkrementalgeber | A, B, T, M=GND | `pullup=10kOhm` eingebaute Pull-ups (0 = keine); `tempo=10ms` Dauer einer Raste; `prellen=0s` Prelldauer der Kontakte |

### Passiv

| Typ | Bauteil | Anschlüsse (mit Vorgabe) | Einstellungen |
|---|---|---|---|
| `r` | Widerstand | A, B | `r=1kOhm` Widerstand |
| `c` | Kondensator | A, B=GND | `c=100nF` Kapazität |
| `rc` | RC-Tiefpass | EIN, AUS, M=GND | `r=10kOhm` Widerstand; `c=1µF` Kapazität |
| `diode` | Diode | A, K |  |

### Treiber

| Typ | Bauteil | Anschlüsse (mit Vorgabe) | Einstellungen |
|---|---|---|---|
| `npn` | NPN-Transistor | B, C, E=GND |  |
| `optokoppler` | Optokoppler | A, K=GND, C, E=GND |  |
| `uln2803` | ULN2803 Treiber | B1, B2, B3, B4, B5, B6, B7, B8, C1, C2, C3, C4, C5, C6, C7, C8 |  |
| `l293` | L293B Motortreiber | EN1=VCC, A1, A2, EN2=VCC, A3, A4, Y1, Y2, Y3, Y4 | `us=12V` Motorspannung |
| `l298` | L298 Doppel-H-Brücke | ENA=VCC, IN1, IN2, ENB=VCC, IN3, IN4, OUT1, OUT2, OUT3, OUT4 | `us=12V` Motorspannung |

### Kommunikation

| Typ | Bauteil | Anschlüsse (mit Vorgabe) | Einstellungen |
|---|---|---|---|
| `terminal` | Serieller Monitor | RX, TX | `baud=9600` Baudrate; `format=8N1` Format, z. B. 8N1, 7E2 |

### ICs

| Typ | Bauteil | Anschlüsse (mit Vorgabe) | Einstellungen |
|---|---|---|---|
| `hc595` | 74HC595 Schieberegister | SER, SRCLK, RCLK, OE=GND, SRCLR=VCC, QA, QB, QC, QD, QE, QF, QG, QH, QS |  |
| `hc166` | 74HC166 Schieberegister (parallel ein) | A=GND, B=GND, C=GND, D=GND, E=GND, F=GND, G=GND, H=GND, SER=GND, LD, CLK, INH=GND, CLR=VCC, QH |  |
| `hc138` | 74HC138 Dekoder 3 auf 8 | A, B, C, G1=VCC, G2A=GND, G2B=GND, Y0..Y7 |  |
| `hc4511` | 74HC4511 BCD-7-Segment-Dekoder | D0, D1, D2, D3, LE=GND, BL=VCC, LT=VCC, A, B, C, D, E, F, G |  |
| `mcp3208` | MCP3208 ADC 12 Bit, SPI | CS, CLK, DIN, DOUT, CH0..CH7, VREF=VCC |  |
| `mcp4822` | MCP4822 DAC 12 Bit, SPI | CS, SCK, SDI, LDAC=GND, VA, VB |  |
| `tc77` | TC77 Temperatursensor, SPI | CS, SCK, SIO | `temp=25` Temperatur in Grad C |
| `as5040` | AS5040 Winkelgeber, SSI | CS, CLK, DO | `winkel=0` Winkel in Grad |
| `pcf8574` | PCF8574 Porterweiterung, I2C | SDA, SCL, A0=GND, A1=GND, A2=GND, INT, P0..P7 | `typ=PCF8574` Typ (PCF8574, PCF8574A) |
| `max127` | MAX127 ADC 12 Bit, I2C | SDA, SCL, A0=GND, A1=GND, A2=GND, CH0..CH7 |  |
| `max521` | MAX521 DAC 8 Bit, I2C | SDA, SCL, A0=GND, A1=GND, OUT0..OUT7 | `ref=5V` Referenzspannung |

## Tests

Zeilen mit Zeitangabe bedienen Eingänge, Zeilen mit `pruefe` vergleichen einen Messwert.

```
100ms: T1 = 1                       Taste drücken
200ms: T1 = 0                       Taste loslassen
300ms: T1 = druck(80ms, prellen=5ms)
0s: P1 = 2.5V                       Potentiometer auf 2,5 V
1s..3s alle 500ms: T2 = druck(50ms)
2s: IG += 3                         Drehgeber drei Rasten weiter
2s: UART0 << "Hallo\n"              Text zum Controller senden
pruefe freq(PB7) == 2Hz +-2%
pruefe wert(LED1) == 1 @ 150ms : "Mit Taste leuchtet die LED"
pruefe duty(PB5) == 25% +-1% @ 100ms..200ms
kuer pruefe isr(TIMER1_COMPA) < 20us : "kurze Interruptroutine"
pruefe text(LCD) enthaelt "Hallo"
pruefe LED1 wie loesung +-10ms      Verlauf wie bei der Musterlösung
```

Hinter `@` steht ein Zeitpunkt oder ein Zeitbereich; ohne Angabe gilt der ganze Test bzw. sein Ende. Vergleiche: `==`, `!=`, `<`, `>`,
`<=`, `>=`, `enthaelt`, `wie loesung`. Hinter `:` steht die Meldung für die Schüler.

| Funktion | Messwert |
|---|---|
| `freq(x)`, `periode(x)`, `duty(x)` | Frequenz, Periodendauer, Tastgrad |
| `hochzeit(x)`, `tiefzeit(x)` | mittlere Dauer der High- bzw. Low-Impulse |
| `u(x)`, `mittel(x)`, `min(x)`, `max(x)`, `welligkeit(x)` | Spannung am Ende, Mittelwert, Kleinst- und Größtwert, Spitze-Spitze-Wert |
| `flanken(x, steigend)` | Anzahl der Flanken (`steigend`, `fallend` oder alle) |
| `reaktion(x, y)` | Zeit von der ersten Flanke an x bis zur nächsten an y |
| `wert(x)` | Pegel eines Pins, Zustand einer LED, Zahl einer Anzeige oder eines Bausteins |
| `text(x)`, `zeile(x, n)` | Text einer Anzeige oder eines Terminals |
| `winkel(x)`, `drehzahl(x)` | Servo, Motor |
| `isr(NAME)`, `cpu()` | längste Dauer einer Interruptroutine, CPU-Last durch Interrupts |
| `reg(NAME)` | Inhalt eines Registers |
| `baud(UART0)` | eingestellte Baudrate |
| `neustarts()`, `meldungen()`, `kurzschluss()` | Abstürze, Hinweise der Simulation, überlastete Verbindungen |

### Unit-Tests

```
=== unittest Umrechnung | punkte=2 ===
#include "letto_test.h"

int quadrat(int x);

TEST(werte)
{
    CHECK_EQ(quadrat(5), 25);
}
```

Zur Verfügung stehen `CHECK(x)`, `CHECK_EQ(ist, soll)`, `CHECK_NEAR(ist, soll, toleranz)` und `CHECK_STR(ist, soll)`. Das `main` der
Schüler wird dabei nicht ausgeführt.

## Programmierstil

Der Abschnitt `stil` legt die Regeln fest, unter `punkte` bekommt der Stil seine Punkte (`stil=2`). Jede verletzte Regel kostet den
unter `abzug` angegebenen Anteil. `aus` schaltet eine Regel ab.

| Regel | Vorgabe | Bedeutung |
|---|---|---|
| `funktionen`, `variablen` | `snake` | Schreibweise: `snake`, `camel`, `pascal`, `gross` |
| `makros`, `typen` | `gross`, `pascal` | Schreibweise von Makros/Konstanten und Typen |
| `kopfkommentar` | `ja` | Beschreibung am Anfang der Datei |
| `magic` | `ja` | Zahlen als Konstanten mit Namen |
| `laenge` | `40` | größte Länge einer Funktion in Zeilen |
| `isr_delay` | `ja` | kein Warten in Interruptroutinen |
| `volatile`, `atomar` | `ja` | Variablen, die Interrupt und Hauptprogramm gemeinsam verwenden |
| `timer0` | `ja` | Timer 0 nicht verstellen, wenn `delay()` oder `millis()` verwendet wird |
| `dateien`, `guard` | `ja` | Dateinamen und Include-Guard |
| `warnungen` | `ja` | Warnungen des Compilers |
| `abzug` | `20%` | Abzug je verletzter Regel |

## Selbst gezeichnete Schaltung

Mit `schaltung=zeichnen` zeichnen die Schüler den Schaltplan. Verglichen werden Bauteile, Werte und Verbindungen mit der
`loesungsschaltung`, nicht die Lage in der Zeichnung. Vertauschte Anschlüsse eines Widerstands oder die Reihenfolge in einer
Reihenschaltung sind gleichwertig. Tests laufen mit der gezeichneten Schaltung; Bauteile, die im Test vorkommen, müssen daher den Namen aus
der Aufgabe haben.

## Schaltplan in der Angabe

`[PIG name ""]` zeigt den Schaltplan, `[PIG name "w60"]` mit 60 % Breite und `[PIG name "pins"]` zusätzlich eine Tabelle der Pinbelegung. `bild` zeichnet die Bauteile bildhaft. Mehrere Angaben werden mit Leerzeichen getrennt, z. B. `[PIG name "pins w60"]`. `[PIG name "demo"]` zeigt Programm und Simulation zum Vorführen oder Ausprobieren, dort wird nichts abgegeben.

## Musterlösung prüfen

**Lösung prüfen** im Konfigurationsdialog übersetzt die Musterlösung und bewertet sie mit allen Tests. Sie sollte 100 % erreichen.
Wer seine Vorlage unverändert abgibt, bekommt keine Punkte. Der Programmierstil zählt erst, wenn zumindest ein Test teilweise bestanden ist.
{% endraw %}
