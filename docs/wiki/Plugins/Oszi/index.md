# Oszi – bedienbares Oszilloskop
Das Plugin **Oszi** zeigt ein Digital-Oszilloskop mit 2 oder 4 Kanälen, das im Browser wie ein echtes Gerät bedient wird:
V/div, Zeitbasis, Trigger, Kopplung, Cursor, automatische Messungen, Mathematik, FFT und XY-Betrieb. Schüler lesen Werte ab
oder stellen das Gerät selbst richtig ein; die Einstellung wird am Server bewertet. Gezeichnet wird mit JavaScript im Browser,
das Bild für Druck und PDF zeichnet derselbe Programmcode.

siehe auch: [Plugins](../index.md), [Logic](../Logic/index.md) für Logikanalysator und Zeitdiagramme

| `design=standard` | `design=tds224` |
|---|---|
| ![Standardgerät](standard.svg) | ![TDS224](tds224.svg) |

Das Design `tds224` hat die Bedienung und den Funktionsumfang eines Tektronix TDS224 mit Messmodul: vier Kanäle, englische
Menüs, Mathematik nur mit + und −, FFT. Das Standardgerät hat den vollen Umfang.

## Bedienung
- **Drehknöpfe:** Mausrad über dem Knopf, Klick auf die rechte oder linke Hälfte (gedrückt halten wiederholt), Ziehen oder
  Pfeiltasten. Im Uhrzeigersinn werden V/div und Zeit/div kleiner, das Bild also größer.
- **Kanaltaste:** schaltet den Kanal ein und zeigt sein Menü; bei sichtbarem Menü schaltet sie ihn aus.
- **Menüs:** über die fünf Tasten neben dem Schirm oder durch Anklicken des Menüfelds.
- **Cursor:** mit der Maus verschieben oder, solange das Cursormenü sichtbar ist, mit den Positionsknöpfen von CH1 und CH2.
- Auf schmalen Anzeigen (Handy) steht unter dem Schirm ein Bedienfeld mit Tasten statt der Knöpfe.

## Signale definieren
Eine Anweisung je Zeile oder durch `;` getrennt, Kommentare mit `//`, Variablen der Frage direkt mit ihrem Namen.
Zahlen dürfen Einheiten haben (`200mV`, `1kHz`, `10us`). Ohne weitere Angaben stellt sich das Gerät wie mit Autoset ein.

| Anweisung | Bedeutung |
|---|---|
| `CH1 = sin(2V,1kHz,offset=1V,phase=30°)` | Sinus mit Scheitelwert und Frequenz, auch `cos`. Winkel in Radiant (`phase=pi/6`) oder mit Einheit (`30°`, `30deg`) |
| `CH1 = sin(U1,2*f1)` | Variablen der Frage (Datensätze und Ergebnisse der Berechnung), auch in Rechnungen und Einstellungen: `CH1.vdiv=U1/2` |
| `CH1 = u` | Variable, die eine Funktion der Zeit `t` ist, z. B. `u=U1*sin(2*pi*f1*t)` |
| `CH1 = if(t<1ms,U1,0V)` | Fallunterscheidung; Dauer bis zur Wiederholung mit `periode=4ms` |
| `{U}`, `{=2*U1}` | Zahlenwert ohne Einheit bzw. mit LeTTo berechneten Ausdruck als Text einsetzen, z. B. `sin({U}V,1kHz)` |
| `rect(1V,1kHz,duty=30%,tr=1us)` | Rechteck von −1 V bis +1 V, Tastgrad, Flankendauer |
| `pwm(5V,1kHz,30%)`, `puls(5V,1kHz,10us)` | Impulse von 0 bis 5 V |
| `tri(1V,1kHz)`, `saw(1V,1kHz)` | Dreieck, Sägezahn |
| `dimmer(325V,50Hz,90°)` | Phasenanschnitt mit Zündwinkel (Radiant oder mit Einheit) |
| `5V`, `2*sin(2*pi*50*t)+0.5*sin(2*pi*150*t)` | Gleichspannung, beliebiger Ausdruck (Zeit `t` in Sekunden) |
| `5*exp(-t/1ms)` mit `periode=10ms` | nicht periodischer Ausdruck, wird nach der Periode wiederholt |
| `rc(pwm(5V,62.5kHz,30%),1k,100nF)`, `cr(...)` | Signal nach einem RC-Tiefpass bzw. CR-Hochpass |
| `data([0,1,3,2],1ms)` | Messwerte mit festem Abstand |
| `uart("Hi",9600)` | digitale Signale wie im Plugin [Logic](../Logic/index.md) (uart, spi, i2c, can, bits, levels, clock), Pegel mit `pegel=3.3V` |
| `S = spi(0xA5,1MHz)`, `CH1 = S.SCK`, `CH2 = S.MOSI` | Leitungen eines Busses auf mehrere Kanäle |

**Achtung:** Hilfssignale nicht wie Teilfragen benennen (`Q0`, `Q1`, …). LeTTo hält solche Namen für Schülereingaben.

## Einstellungen eines Kanals

| Einstellung | Bedeutung |
|---|---|
| `CH1.vdiv=500mV`, `CH1.pos=-1` | Empfindlichkeit je Teilung (Anzeige), Lage der Nulllinie in Teilungen |
| `CH1.kopplung=dc`, `ac`, `gnd` | Kopplung |
| `CH1.tastkopf=10`, `CH1.probe=1` | Teiler des angeschlossenen Tastkopfs, Einstellung im Gerät (Standard: passend). Sind sie verschieden, zeigt das Gerät wie in der Praxis falsche Werte |
| `CH1.invert=on`, `CH1.bw=on`, `CH1.on=off` | invertiert, Bandbreitenbegrenzung, Kanal ausgeschaltet |
| `CH1.rauschen=5mV`, `CH1.pegel=3.3V` | Rauschen am Signal, Pegel eines digitalen Signals |

## Einstellungen des Geräts

| Einstellung | Bedeutung |
|---|---|
| `design=standard`, `design=tds224` | Aussehen und Funktionsumfang |
| `kanaele=2`, `kanaele=4` | Kanalzahl des Standardgeräts |
| `show=geraet`, `show=schirm` | ganzes Gerät oder nur der Schirm |
| `sdiv=200us`, `hpos=1ms` | Zeitbasis, Zeit der Bildmitte nach dem Trigger |
| `trigger=CH1:fall:1V` | Quelle (auch `line`), Flanke `rise` oder `fall`, Pegel (sonst Mitte), Kopplung `ac`, `noise`, `hf`, `lf` |
| `modus=auto`, `normal`, `single`; `holdoff=1ms` | Triggermodus, Sperrzeit |
| `cursor=zeit:-1,1`, `cursor=spannung:CH1:2,-2` | Cursor in Teilungen ab der Bildmitte |
| `messung=CH1:freq,CH1:pp` | bis zu vier Messungen: freq, periode, pp, mean, rms, crms, max, min, ampl, anstieg, abfall, pw, nw, duty |
| `math=CH1-CH2`, `math=fft(CH1,hann,x2)` | Rechenkurve (+, −, beim Standardgerät auch *); Spektrum in dBV mit Fenster `hann`, `flat`, `rect` und Zoom 1, 2, 5, 10 |
| `xy=on`, `erfassung=sample`, `peak`, `avg:16` | XY-Darstellung, Art der Erfassung |
| `rauschen=on` | Rauschen des Geräts (oder in Teilungen, z. B. `0.1`) |
| `interaktiv=off` | ohne Bedienung |
| `sperre=autoset,messung,cursor,math,fft` | gesperrte Funktionen, damit der Schüler selbst einstellt und abliest |
| `start=verstellt` | das Gerät startet mit unbrauchbaren Einstellungen |
| `title=Text` | Name am Schirm links oben |

| FFT eines Rechtecks | XY-Betrieb | Zeitcursor |
|---|---|---|
| ![FFT](fft.svg) | ![XY](xy.svg) | ![Cursor](cursor.svg) |

### Messverhalten
Das Gerät tastet wie ein echtes ab: 2500 Punkte je Bild, höchstens 1 GS/s, 8 Bit. Bei zu langsamer Zeitbasis entsteht
Aliasing, übersteuerte Kurven werden abgeschnitten und Messwerte mit `?` gekennzeichnet. Ohne gültigen Trigger läuft das Bild
im Modus Auto durch, im Modus Normal bleibt es stehen. Ab 100 ms/div läuft das Bild im Auto-Modus als Scan durch.

## Bilder im Text
`[PIG Oszi1 ""]`, `[PIG Oszi1 "w60"]` (60 % Breite), `[PIG Oszi1 "show=schirm;w50"]`, `[PIG Oszi1 "design=tds224;sdiv=1ms"]`.
Einstellungen im PIG gelten nur für dieses Bild. Im Druck erscheint das ganze Gerät, mit `show=schirm` nur der Schirm.

## Werte ablesen lassen
Der Schüler misst am Gerät und trägt das Ergebnis in ein gewöhnliches Antwortfeld ein. Der Browser erhält nur die
Abtastwerte des Signals, nicht die Formel mit Amplitude und Frequenz. Sollen automatische Messungen nicht helfen:
`sperre=messung,autoset`.

## Schülereingabe: Gerät einstellen
In einer Teilfrage vom Typ Plugin stellt der Schüler das Gerät ein. Jedes Kriterium zählt gleich viel, knapp daneben gibt es
die Hälfte.

| Kriterium | Bedeutung |
|---|---|
| `input=einstellen` | Signal 4 bis 8 Teilungen hoch, 2 bis 5 Perioden, stehendes Bild |
| `hoehe=4..8`, `perioden=2..5` | Signalhöhe in Teilungen (vollständig sichtbar), Zahl der Perioden |
| `trigger=CH1`, `flanke=fall` | stehendes Bild mit dieser Quelle und Flanke |
| `kopplung=ac`, `tastkopf` | Kopplung, richtiger Tastkopffaktor im Menü |
| `kanal=CH1+CH2` | geprüfte Kanäle (sonst alle mit Signal) |
| `cursor=periode:5%` | Cursorabstand ist die Periode, `pp`, ein Zeitwert `1ms` oder eine Spannung `2V`; Toleranz nach `:` |
| `fft`, `xy` | Spektrum bzw. XY-Darstellung eingeschaltet |

Beispiel mit der Definition

```
CH1 = sin(1V,1kHz)
start=verstellt
sperre=autoset
```

und der Teilfrage `Oszi1:input=einstellen(hoehe=4..8, perioden=2..5, trigger=CH1)`. Der Schüler sieht zuerst:

![Startbild mit start=verstellt](verstellt.svg)

## Rechenfunktion
In Formeln der Frage (Lösungsfeld, Maxima-Feld mit LeTTo-Parser, `{=...}` im Text) liefert `plugin("Oszi1","CH1","freq")`
einen Kennwert des Signals mit Einheit. Die Frage muss mit dem LeTTo-Parser rechnen, nicht mit Maxima.

| Kennwert | Bedeutung |
|---|---|
| `freq`, `period` | Frequenz, Periodendauer |
| `pp`, `max`, `min`, `mean` | Spitze-Spitze-Wert, Extremwerte, Gleichanteil |
| `rms`, `acrms` | Effektivwert mit bzw. ohne Gleichanteil |
| `pw`, `nw`, `duty`, `rise`, `fall` | Impulsbreiten, Tastgrad (0 bis 1), Anstiegs- und Abfallzeit (10 bis 90 %) |
| `vdiv`, `plugin("Oszi1","sdiv")` | eingestellte V/div und Zeitbasis |
