# Ausführen eines Pfades 
(Projektbeschreibung, Finn)      
      
In diesem Teil werde ich genau erläutern wie der EV3 einen Pfad ausführt. Eine grobe Beschreibung wie der Pfad erstellt und ausgeführt wird, wird [hier](https://github.com/jld3103/EV3-Navigator/wiki#programmablauf) beschrieben.

## Pfad ausführen
Um einen Pfad ausführen auszuführen, gibt es auf dem EV3 die Funktion "path" die immer aufgerufen wird wenn der EV3 eine Nachricht auf dem Kanal "path" bekommt. Im folgendem werden Ausschnitte der Funktion erklärt:     
``` python
	commands = value.split("|")

	# Execute all command for this path...
	for command in commands:
		channel = command.split(":")[0]
		value = command.split(":")[1]
```
In diesem Abschnitt werden die empfangenen Daten in die einzelnen Befehle aufgeteilt. Der channel sagt in diesem Fall immer die Aktion des Roboters ("forward" oder "turn") und "value" gibt den Wert der Aktion an, z.B. wie viel Quadrate der Roboter nach vorne fahren soll oder zu welcher Orientierung der Roboter sich drehen soll.
``` python 
		# If the channel is 'forward', drive the number of squares forward...
		if channel == "forward":
			## [... (Get current orientation)]	
			
			for i in range(int(value)):
				## [... (Check if there is a wall)]
				move = self._1Forward(orientation = orientation)
				# Check if 1Forard was successfull...
				if move != "success":
					## [...]
					return ("path", move)
```
In diesem Teil wird der Roboter um die vorgegebene Anzahl von Quadraten nach vorne gefahren. Am Anfang jedes Durchlaufes wird [gemessen](#erkennen-eines-hindernisses) ob der Roboter vor einer Wand steht oder nicht. Um ein Quadrat nach vorne zu fahren wird die Funktion '[_forward](#30-cm-nach-vorne-fahren)' aufgerufen.
``` python
		# If the channel is 'turn', turn the robot to position...
		elif channel == "turn":
			value = int(value)
			newOrientation = self.orientation
			while newOrientation != value:
				# Turn in the correct dircection...
				## [... (Choose direction and run turning)]
```
Wenn der Kanal 'turn' ist, dann dreht sich der Roboter bis er an der Zielorientierung angekommen ist. Wie der Roboter sich genau 90° dreht, wird in dem Abschnitt [90° Drehen](#90-drehen) genau beschrieben.

## Erkennen eines Hindernisses
Um ein Hindernis zu erkennen nutzen wir mehrere Methoden. Im Normalfall sollte es so sein, dass der Roboter über den Distanzsensor (Infrarot oder Ultraschall) das Hindernis wahrnimmt, doch es kann passieren, dass das Hindernis zu niedrig oder zu schmal ist um wahrgenommen zu werden. In diesen Fällen wird der Tastsensor aktiviert und der Roboter bekommt das Hindernis ebenfalls mit. Die Distanz ab der der Roboter ein Hindernis wahrnimmt, kann man in der Benutzeroberfläche in der Menübar unter dem Punkt "Calibrate distance" einstellen (Genaueres im Abschnitt [Kalibrieren](https://github.com/jld3103/EV3-Navigator/wiki#kalibrieren)).      
``` python
def isWall(self):
    """Check if the next square is a wall"""
    distance = self.sendDistanceValue(None)[1]
    if distance != "Device not connected":
        if distance <= self.calibrateWallDistance:
            info("There is a wall")
            return True
    else:
        error("Cannot check if there is a wall (Distance sensor not connected)")
        return False
    logging.info("There is no wall")
return False
```
Die Funktion "isWall" ist ein Ausschnitt von unserem Programm und wird immer vor dem vorwärts fahren aufgerufen und prüft mithilfe des Distanzsensors ob das nächste Quadrat belegt ist oder nicht. Zuerst wird die aktuelle Distanz gemessen (Z. 3) und dann wird falls der Distanzsensor verbunden ist geguckt, ob die gemessene Distanz kleiner ist als die Kalibrierte Distanz. Falls dies der Fall ist liefert die Funktion "True" zurück und der Roboter weiß dass dort eine Wand ist.     
Während der Fahrt wird nur noch auf den Tastsensor geachtet, da man nicht genau weiß welche Distanz zum nächsten Quadrat gehört. Falls während der Fahrt der Tastsensor aktiviert wird, fährt der Roboter wieder zu der Start Position des jeweiligen Kommandos zurück.      
Bei der Drehung wird nur auf den Tastsensor geachtet und zusätzlich sollen die Gyro-Daten mit einbezogen werden. Mehr dazu im Abschnitt [90° Drehen](https://github.com/jld3103/EV3-Navigator/wiki#90-drehen)      

## 90° Drehen
Um mit dem Roboter immer genau 90° nach rechts oder links zu drehen nutzen wir ein Gyroskop. Das Gyroskop gibt uns immer die aktuelle Rotation in Grad gegenüber der Einschaltposition zurück. Somit können wir vor dem Drehen die aktuelle Rotation messen und solange drehen, bis der Roboter exakt 90° nach rechts oder links gedreht hat. 
Während des Drehens überprüfen wir zusätzlich den Tastsensor. Wenn der aktiviert wird dreht der Roboter sich wieder in die Ursprungsposition zurück und meldet einen Fehler, da eigentlich in diesem Quadrat keine Wand sein sollte und er sich so sozusagen in einer Wand befindet.      
Ein weiteres Verfahren soll sein, dass der Roboter prüft, ob er sich überhaupt dreht, oder ob er aus irgendeinem Grund blockiert wird und so wie bei der Aktivierung des Tastsensors vorgehen sollte.   

## 30 cm nach vorne fahren
Um mit dem Roboter möglichst genau 30 cm geradeaus zu fahren haben ich unterschiedliche Varianten ausprobiert. Dieses [Experiment](#experiment-verbessern-der-motorgenauigkeit) ist weiter unten genauer erläutert.     
Ablauf der "_1Forward" Funktion:
1. Am Anfang der "_1Forward" Funktion wird die aktuelle Orientierung des Roboters anhand des Gyrosensors gemessen. Da es sein kann das der Sensor kurz nicht abgefragt werden kann, wird so lange gewartet bis der Roboter den Wert erhält.
2. Als nächstes werden die Motoren mit der kalibrierten Zeit und Geschwindigkeit gestartet. Nachdem der Roboter losgefahren ist, werden in einer While-Schleife der Tastsensor und der Gyrosensor bis der Roboter wieder steht abgefragt.
3. Wenn der Tastsensor gedrückt oder der Pfad gestoppt wurde, wird der Roboter gestoppt und an die alte Tachoposition zurückgefahren:
4. Damit der Roboter möglichst geradeaus fährt, wird an dieser Stelle die Geschwindigkeit des rechten Motors so verändert, dass der Roboter laut dem Gyrosensor geradeaus fährt. Das Problem bei der Sache ist, dass beim Fahren der Wert des Gyrosensors sich verändert ohne dass der Roboter sich wirklich bewegt hat. Aus diesem Grund haben wir diesen Abschnitt aktuell auskommentiert. Hierzu ein Auszug aus dem Programm:
``` python
         # Set the speed of the right motor to drive forward...
        if mode == "forward":
            newSpeed = self.calibrateForwardRight + (currentOrientation-orientation) * 10
            self.motorR.run_forever(speed_sp=newSpeed)
```

### Experiment: Verbessern der Motorgenauigkeit
In diesem Experiment probieren wir zwei unterschiedliche Methoden zum Ansteuern der Motoren aus. Die beiden Möglichkeiten sind die Zeit und Geschwindigkeit von den Motoren zu setzen oder die Motoren zu einer bestimmten Tacho Position zu fahren. Bei beiden Optionen müssen die Motoren vorher Kalibriert werden um die gewünschte Distanz möglichst genau zu fahren, was wir später mit einem extra Dialog unter dem Punkt „EV3/CalibrateForward“  in der Menüleiste der Benutzeroberfläche gelöst haben. Doch in diesem Experiment muss man die Kalibrierung dem Programm übergeben.
Um herauszufinden welche Methode genauer ist, haben wir ein kleines [Testprogramm](https://github.com/jld3103/EV3-Navigator/blob/master/experiments/motorAccuracy.py) geschrieben.
#### Aufbau 
Der Aufbau dieses Experiments ist sehr einfach. Man braucht einfach nur ein 30 cm Maßband und einen EV3. Den EV3 muss man möglichst parallel zum Maßband stellen um festzustellen ob der Roboter geradeaus fährt. Je nachdem welche der beiden Methoden man testen möchte, muss man in der Zeile 46 des Programmes den richtigen Funktionsnamen einsetzen (tachoPosition oder timeAndSpeed).

#### Ausführung
Wenn alles so aufgebaut ist, wie [oben](#aufbau) beschrieben, muss man das [Testprogramm](https://github.com/jld3103/EV3-Navigator/blob/master/experiments/motorAccuracy.py) mit den Argumenten Zeit, Geschwindigkeit rechts und Geschwindigkeit links bzw. Geschwindigkeit, Tachoeinheiten rechts und Tachoeinheiten links aufrufen. Dann muss man nur noch beobachten bei welcher Variante der Roboter genauer am Ziel ankommt.

#### Ergebnis
Das Ergebnis von unserem Experiment ist, dass man mit dem setzen der Zeit und Geschwindigkeit auf bessere Ergebnisse kommt als mit dem setzen der Tachoeinheit. Hierbei handelt es sich um einen Unterschied von ca. einem cm. Also werden wir in unserem Projekt Variante eins benutzen.    

### Gyrodaten empfangen
Zuerst haben wir uns vorgenommen den MPU9250-9Axis Senor zu benutzen. Die Vorteile an dem Sensor sind, dass man nicht nur die Gyrodaten bekommt, sondern auch noch mag- und acceldaten. Die Gyrodaten geben die Rotation gegenüber der Einschaltposition an und helfen uns dabei möglichst genau 90° zu drehen. Im folgenem Experiment habe ich versucht den Sensor mit dem Ev3 zu verbinden:
           
In diesem Experiment versuchen wir die Daten des 9-Axen Sensors auf dem EV3 zu empfangen. Wir kommunizieren nicht auf dem direkten Weg sondern über einen [Arduino](https://www.arduino.cc). Der Arduino ist ein Microcontroller basiert auf dem ATmega328. Zwischen dem EV3 und dem Arduino nutzen wir das Protokoll [I2C](https://de.wikipedia.org/wiki/I%C2%B2C) und zwischen Arduino und MPU9250 benutzen wir dad Protokoll SPI.

#### Aufbau
Für den Aufbau brauch man einen EV3, einen Arduino und einen MPU9250-Sensor. Der Aufbau um den Arduino mit dem EV3 zu verbinden ist in diesem [howto](https://www.dexterindustries.com/howto/connecting-ev3-arduino/) beschrieben ([image](https://32414320wji53mwwch1u68ce-wpengine.netdna-ssl.com/wp-content/uploads/2013/02/I2C-and-Pullup-Resistors1-300x268.png)). Hier Zwischne dem Sensor und dem Arduio muss man die folgenden Pins verbinden:        
        
| MPU9250   | Arduino Uno   |
| :-------- | :------------ |
| VCC       | 3.3V          |
| GND       | GND           |
| SCL       | SCK (Pin 13)  |
| SDA       | MOSI (Pin 11) |
| AD0       | MISO (Pin 12) |
| NCS       | SS (Pin 10)   |
| FSYNC     | GND           |     
     
#### Ausführung
Wenn alles richtig verbunden ist und auf dem Arduino [das](https://github.com/jld3103/EV3-Navigator/blob/master/arduino/main.cpp) Programm läuft, muss man das [Beispielprogramm](https://github.com/jld3103/EV3-Navigator/blob/master/experiments/receive.py) mit einem der Argumente "A", "G", "M" oder "T" starten. Dieses Argument gibt an ob die Accel-, Gyro-, Mag- oder Tempdaten abgefragt werden.

#### Ergebnis
Das Ergebnis des Experiments ist, dass man in der Konsole zum Beispiel eine Ausgabe wie "0.14:0.01:0.00" sieht. Der Doppelpunkt trennt die 3 Achsen des Sensors. Das bedeutet, dass wir die Sensordaten auf dem EV3 empfangen können. Bei dem Versuch diese Daten auswerten zu können, bin ich auf folgendes Problem gestoßen:     
Ich kann nur die Rotation um die X- und Y-Achse und nicht die um die Z-Achse berechen. Ich vermute, dass deiser Fehler mit der Schwerkraft zu tun hat, da es egal ist wie der Sensor eingeschaltet wurde und sich die Werte bei einer Drehung um die vertikale Achse nicht veränder. Somit kann man diese Rotation nicht ausrechenen. Wahrscheinlich ist dies trotzdem möglich und ich habe an dieser Stelle einen Fehler gamachtDa aber die Z-Achse genau die Achse ist die wir in unserem Versuch brauchen und wir keinen weitere Zeit mehr hatten um das Problem genauer zu analysieren, sind wir zu dem Schluss gekommen den fertigen Gyrosensor im EV3-set zu benutzen. 