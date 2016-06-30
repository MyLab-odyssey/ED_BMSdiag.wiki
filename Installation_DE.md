**Kurzanleitung ED_BMSdiag-Installation**

1. [Arduino IDE herunterladen](https://www.arduino.cc/en/Main/Software) und installieren

2. Den [ED_BMSdiag-Code von Github herunterladen](https://github.com/MyLab-odyssey/ED_BMSdiag) und in entsprechende Verzeichnisse bewegen:

	Bei Windows und OS X erstellt die Arduino-Software nach der Installation ein „Arduino“-Verzeichnis im „Dokumente“-Ordner des jeweiligen Nutzers. Darin bitte die Daten von Github so ablegen:<p align="left">
	<img  src="pictures/Arduino_folder_structure.png" /><p/>
3. Die Arduino-Entwicklungsumgebung (IDE) starten **und sich damit vertraut machen!**

  Zum Beispiel für einen ersten Test den „Blink“-Sketch (Sketch = kleines Testprogramm) laden:
  - Datei > Beispiele > 01. Basics > Blink
  - Dann den Arduino per USB-Kabel mit dem Rechner verbinden und im IDE anmelden:
  - Werkzeuge > Board > Arduino/Genuino Uno anwählen
  - Werkzeuge > Port auf den COM-Port (Win) oder /dev/… (Linux, OS X) setzen.
	<p align="left">
	<img  src="pictures/Arduino_IDE.png" /><p/>

  Den Sketch ("Blink") kompilieren und hochladen (1). Blinkt die LED am Board? Wurden Fehler gemeldet?

4. EB_BMSdiag.ino öffnen und auf den Arduino hochladen.
über: Datei > Sketchbook > sketches > ED_BMSdiag > ED_BMSdiag

5. Als ersten Test den seriellen Monitor (2) starten. **(Zeilenumbruch (CR) und Baudrate 115200 überprüfen / einstellen).**

	Wenn die Ausgabe OK ist, das CAN-Shield mit dem ODB-Port verbinden und in der Eingabezeile (serieller Monitor) ENTER drücken, nachdem CONNECTED (=verbunden) angezeigt wurde.

<p align="left">
<img  src="pictures/Arduino_IDE_serieller_Monitor.png" /><p/>
