# Ausführen eines Pfades 
(Projektbeschreibung, Finn)      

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
Während des Drehens überprüfen wir zusätzlich den Tastsensor. Wenn der aktiviert wird dreht der Roboter sich wieder in die Ursprungsposition zurück und meldet einen Fehler, da eigentlich in diesem Quadrat keine Wand sein sollte und er sich so eigentlich in einer Wand befindet.      
Ein weiteres Verfahren soll sein, dass der Roboter prüft, ob er sich überhaupt dreht, oder ob er aus irgendeinem Grund blockiert wird und so wie bei der Aktivierung des Tastsensors vorgehen sollte.   

## 30 cm nach vorne fahren
Um mit dem Roboter möglichst genau 30 cm geradeaus zu fahren haben ich unterschiedliche Varianten ausprobiert. Dieses [Experiment](#experiment-verbessern-der-motorgenauigkeit) ist weiter unten genauer erläutert.     
Im folgenden Code sieht man die Funktion die aufgerufen wird um 30 cm nach vorne zu fahren (Es ist nicht die komplette Funktion abgebildet):
```python
def _1Forward(self, orientation = None):
    """Drive one square forward"""
    info("1 forward")
```
Hier wird die aktuelle Orientierung des Roboters anhand des Gyrosensors gemessen. Da es sein kann das der Sensor kurz nicht abgefragt werden kann, wird so lange gewartet bis der Roboter den Wert erhält:
``` python
    # Notice the current orientation...
    if orientation == None:
        orientation = "Device not connected"
        while orientation == "Device not connected":
            orientation = self.sendGyroValue(None)[1]
            if orientation == "Device not connected":
                time.sleep(0.1)
```
Als nächstes werden die Motoren mit der kalibrierten Zeit und Geschwindigkeit gestartet: 
``` python
    # Run the motors...
    self.motorR.run_timed(time_sp=self.calibrateForwardTime, speed_sp=self.calibrateForwardRight)
    self.motorL.run_timed(time_sp=self.calibrateForwardTime, speed_sp=self.calibrateForwardLeft)
```
Nachdem der Roboter losgefahren ist, werden in einer While-Schleife der Tastsensor und der Gyrosensor bis der Roboter wieder steht abgefragt:
``` python
    # Wait until the motors stop...
    while self.motorL.is_running or self.motorR.is_running:
```
Wenn der Tastsensor gedrückt oder der Pfad gestoppt wurde, wird der Roboter gestoppt und an die alte Tachoposition zurückgefahren:
``` python
        # If the touch sensor is pressed or the path is stopped drive back to start position...
        if tsValue or self.stopPath:
            # Stop turning...
            self.motorR.stop()
            self.motorL.stop()
            result = "failed"
            if self.stopPath:
                self.stopPath = False
                result = "stopped"
            # Drive to old postion...
            self.motorR.run_to_abs_pos(position_sp=absPositionR, speed_sp=self.calibrateForwardRight)
            self.motorL.run_to_abs_pos(position_sp=absPositionL, speed_sp=self.calibrateForwardLeft)
            mode = "backward"
```
Damit der Roboter möglichst geradeaus fährt, wird an dieser Stelle die Geschwindigkeit des rechten Motors so verändert, dass der Roboter laut dem Gyrosensor geradeaus fährt. Das Problem bei der Sache ist, dass beim Fahren der Wert des Gyrosensors sich verändert ohne das der Roboter sich wirklich bewegt hat. Aus diesem Grund haben wir diesen Abschnitt aktuell auskommentiert.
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