# Definition von Plugins
Siehe auch [Hilfe zu Plugins](../index.md)
<br>![800px-ClipCapIt-180831-203205.PNG](800px-ClipCapIt-180831-203205.PNG)

Mit dem Dialog zur Definition von Plugins können Sie für die Frage [Plugins](../index.md) vorbereiten. 
Mit der Auswahlbox zur Pluginauswahl 
<br>![250px-ClipCapIt-180831-203504.PNG](250px-ClipCapIt-180831-203504.PNG)
können Sie das gewünschte Plugin selektieren und mit dem Button **Hinzufügen** zur Liste der **Geladenen Plugins** hinzufügen.
<br>![350px-ClipCapIt-180831-204337.PNG](350px-ClipCapIt-180831-204337.PNG)

In der tabellarischen Übersicht der **Geladenen Plugins** können Sie den Namen und die Paramter für das Plugin definieren. Wenn der Cursor auf einer Zeile der geladenen Plugins steht, wird im rechten Bereich des Dialogs die zum Plugin gehörende Hilfe eingeblendet, die die Parameterdefinition erleichtern soll.

Wenn die Paramter gültig sind und das Plugin aus diesen Paramtern eine Grafik erzeugen kann, wird diese im Vorschau-Bereich angezeigt.

Mit dem ![25px-ClipCapIt-180831-204042.PNG](25px-ClipCapIt-180831-204042.PNG)-Button können Sie ein Plugin wieder löschen.
Mit dem ![25px-ClipCapIt-180831-204115.PNG](25px-ClipCapIt-180831-204115.PNG)-Button bekommen Sie die vollständige Hilfe zum Plugin angezeigt.

### Datensätze anlegen (LeTTo-App) {#datensaetze-anlegen}

Manche Plugins (zB. [Wsr](../Wsr/index.md) für die Bauteile `R1`, `C1`, …) legen beim **Übernehmen** automatisch
Datensätze für die Frage an. Im Plugin-Dialog der LeTTo-App steht dafür in jeder Zeile das Häkchen **„Datensätze“**
(standardmäßig an). Ist es aus, werden für dieses Plugin keine Datensätze angelegt, und bereits gelöschte Datensätze
kommen nicht wieder. Das ist nötig, wenn die Bauteilwerte in Maxima berechnet werden sollen, zB. aus
[Schülereingaben](../../Fragen/SchuelereingabenWeiterverwenden/index.md#bauteile-eines-plugins-mit-eingaben-berechnen).
Die Einstellung wird mit der Frage gespeichert (auch im `.lto`-Export).

<img src="plugin-dialog-datensaetze.png" style="width:800px">

Im Bild legt Plugin1 (Wsr) keine Datensätze für `R1` und `C1` an, Plugin2 (Plot) wie gewohnt.

Kategorie:Dialoge [Plugins](../index.md)

