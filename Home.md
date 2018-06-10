# EV3-Navigator
Von Jan-Luca D. und Finn G.      
## Projektbeschreibung
In unserem Projekt geht es um einen Roboter der mit Hilfe einer [Benutzeroberfläche](#benutzeroberfläche) auf einem Computer durch den [Raum](#raum-widget) geleitet wird. Der Roboter weiß anfangs nicht wie groß der Raum ist und geht von einem unendlich großen leeren Raum aus. Der Benutzer kann in der Oberfläche den aktuell bekannten Raum sehen und durch aussuchen eines Ziels den Roboter an bestimmt stellen im Raum leiten. Während des Fahrens erkundet der Roboter den Raum und meldet über Bluetooth alle Hindernisse die den Weg blockieren. Somit entsteht mit der Zeit ein immer genaueres Bild vom gesamten Raum. Der Raum wird in 30 x 30 cm großen Quadraten dargestellt. Jedes Quadrat hat 2 Zustände: Frei und belegt (Wand). Um den schnellsten Weg um alle Wände durch den Raum zu finde nutzen wir den Suchalgorithmus A*.      

## Reale Situation
Das Projekt kann für die Navigation im Auto genutzt werden. Aktuell gibt es sehr viele Experimente mit autonomen Autos, die vollständig computergesteuert fahren sollen. Wir versuchen dies auch in einem kleinen Maßstab mit dem ev3, aber unser Projekt ist nur ein Modell und kann mit unseren Mitteln nicht die nötige Genauigkeit für die Realität bieten.     

## Programmablauf
1.	Der Benutzer markiert ein Ziel für den EV3.
2.	Der [A* Algorithmus](#a-algorithmus) sucht den schnellsten Weg zum markierten Ziel.
3.	Falls der Pfad möglich ist sendet der PC ihn an den EV3. Ansonsten informiert er den Benutzer.
4.	Der EV3 teilt den Pfad in die einzelnen Kommandos auf.
5.	Der EV3 führ die Kommandos alle nacheinander aus und informiert den PC über die aktuelle Position und Orientierung.
	* Falls ein Kommando aufgrund eines Hindernisses nicht ausgeführt werden kann, sendet der EV3 das Hindernis an den PC.
	* Der PC trägt das Hindernis ein und startet bei Punkt 2 neu. 

## Erkennen eines Hindernisses
Um ein Hindernis zu erkennen nutzen wir mehrere Methoden. Im Normalfall sollte es so sein, dass der Roboter über den Distanzsensor (Infrarot oder Ultraschall) das Hindernis wahrnimmt, doch es kann passieren, dass das Hindernis zu niedrig oder zu schmal ist um wahrgenommen zu werden. In diesen Fällen wird der Tastsensor aktiviert und der Roboter bekommt das Hindernis ebenfalls mit. Die Distanz ab der der Roboter ein Hindernis wahrnimmt, kann man in der Benutzeroberfläche in der Menübar unter dem Punkt "Calibrate distance" einstellen (Genaueres im Abschnitt [Kalibrieren](#kalibrieren)).      
Vor dem vorwärts fahren prüft der Roboter immer ob das nächste Quadrat belegt ist oder nicht (Mit dem Distanzsensor). Während der Fahrt wird nur noch auf den Tastsensor geachtet, da man nicht genau weiß welche Distanz zum nächsten Quadrat gehört. Falls während der Fahrt der Tastsensor aktiviert wird, fährt der Roboter wieder zu der Start Position des jeweiligen Kommandos zurück.      
Bei der Drehung wird nur auf den Tastsensor geachtet und zusätzlich sollen die Gyro-Daten mit einbezogen werden. Mehr dazu im Abschnitt [90° Drehen](#90-drehen)      

## 90° Drehen
Um mit dem Roboter immer genau 90° nach rechts oder links zu drehen nutzen wir ein Gyroskop. Das Gyroskop gibt uns immer die aktuelle Rotation in Grad gegenüber der Einschaltposition zurück. Somit können wir vor dem Drehen die aktuelle Rotation messen und solange drehen, bis der Roboter exakt 90° nach rechts oder links gedreht hat. 
Während des Drehens überprüfen wir zusätzlich den Tastsensor. Wenn der aktiviert wird dreht der Roboter sich wieder in die Ursprungsposition zurück und meldet einen Fehler, da eigentlich in diesem Quadrat keine Wand sein sollte und er sich so eigentlich in einer Wand befindet.      
Ein weiteres Verfahren soll sein, dass der Roboter prüft, ob er sich überhaupt dreht, oder ob er aus irgendeinem Grund blockiert wird und so wie bei der Aktivierung des Tastsensors vorgehen sollte.       

## Kalibrieren
Je nachdem wie voll der Akku ist oder was es für einen Untergrund gibt kann es sein, dass der Roboter sich unterschiedlich verhält. Dieses Problem haben wir auf eine recht simple Art und Weise gelöst. Wir haben unter dem Punkt EV3 in der Menüleiste der Benutzeroberfläche alle EV3 Einstellungen aufgelistet. Derzeit sind es nur 2 Punkte um das vorwärts Fahren und den Distanzsensor zu Kalibrieren. Um die Kalibrierung auszuführen, wählen sie einfach den richtigen Unterpunkt aus und verschieben sie die Schieberegler so lange bis Sie das gewünschte Ergebnis haben.       
Beim Kalibrieren des vorwärts Fahren müssen sie die Geschwindigkeit des rechten und linken Motors einstellen und die Zeit wie lange der Roboter fahren soll. Um die aktuellen Einstellungen zu testen klicken sie einfach auf den „Try“ Button. Machen sie dies solange, bis der Roboter exakt 30 cm nach vorne fährt.       
Um den Distanzsensor zu testen müssen Sie einfach den Wert des Distanzsensors bei einer Entfernung von 45 cm von der Achse des Roboter in der Kommandozeile ablesen und mit einer kleinen Toleranz am Schieberegler einstellen. Der eingestellte Wert definiert ab welcher Distanz der Roboter ein Hindernis sieht.       

## Programmstruktur 
![Programmstruktur](https://raw.githubusercontent.com/wiki/jld3103/EV3-Navigator/img/Programmplan.png)      
In diesem Bild sieht man die Komplette Programmstruktur (9-axis Sensor und MPU9250.py werden sich wahrscheinlich noch ändern). Hier kann man sehr gut erkennen, dass sich unser Projekt gut in drei Teile trennen lässt: „EV3“, „Communication“ und „Remote“. Die einzelnen Bereiche werden in getrennten Abschnitten genauer beschrieben. Zusätzlich sieht man in der Grafik noch alle Dateien die Teil unseres Projektes sind. Nur die globalen Dateien sind im Bild nicht vorhanden.    
  
## Benutzeroberfläche
Die Benutzeroberfläche stellen wir mit Hilfe von [PyQt](https://wiki.python.org/moin/PyQt) da. PyQt ist eine umfangreiche Python Graphik Bibliothek.      
Im folgenden Bild sehen Sie ein Screenshot von der Benutzeroberfläche:      
![Programm](https://raw.githubusercontent.com/wiki/jld3103/EV3-Navigator/img/screen.png)      
In diesem Screenshot sehen Sie 3 Widgets: Raum (Links), 3D Roboter (Rechts oben) und die Kommandozeile (Rechts unten)

### Raum Widget
In dem room Widget wird der aktuell bekannte Raum dargestellt. Dieser Raum wird in einem zweidimensionalem Array dargestellt und besteht aus beliebig vielen Quadraten. Jedes Quadrat kann in einer von 7 verschiedenen Farben dargestellt werden, welche alle eine unterschiedliche Bedeutung haben.      
Alle Bedeutungen der Farben: **Gelb**: Aktuelle Position des Roboters; **Blau**: Der Pfad, den der Roboter gerade Fährt; **Hellblau**: Der Pfad, der genommen wird wenn man die Endposition auswählt; **Weiß**: Hindernisse; **Grau**: Boden; **Grün**: Quadrate die als nächstes vom A* Algorithmus genommen werden könnten; **Rot**: Quadrate die mit dem A* Algorithmus nicht zum Ziel geführt haben. Zusätzlich gibt es immer ein rotes Dreieck auf dem gelben Quadrat, was die Orientierung der Roboters anzeigt.      
Das room Widget hat einige Funktionen. Durch einen einfachen Links klick, wählt man den hellblau vorgeschlagenen Pfad aus und wenn man während eines Linksklick die Maus bewegt, kann man die Karte des Raumes bewegen. Zusätzlich gibt es die Möglichkeit rein und raus zu zoomen. Ein rechtsklick öffnet ein Kontextmenü mit weitern Möglichkeiten. Dort kann man den kompletten Raum zurücksetzen, Start- und Endposition des Pfades setzen und den aktuell ausgeführten Pfad stoppen.
Im der Menüleiste gibt es unter dem Punkt „Room“ noch ein paar Einstellmöglichkeiten. Man kann die „Sets“ aktivieren und deaktivieren (Sets zeigen spezielle Quadrate von A* an), den „Floor“ aktivieren und deaktivieren (Um Performance zu sparen) und man kann den „Preview path“ ausblenden (Das ist der Path der hellblau als Vorschau angezeigt wird), falls man Rechenleistung sparen muss, ausblenden.      

### 3D Roboter Widget
Dieses Widget dient vor allem zur Überschicht der vom Roboter wahrgenommenen Werte. Hier kann man schnell erkennen ob der Roboter das Umfeld falsch wahrnimmt, oder ob es Fehler im Programm sind (Also mehr für Debugging). In der Grafik werden alle sensorwerte dargestellt: Der Farbsensor erscheint in der Farbe des Untergrunds, der Distanzsensor hat eine Farbverlauf von Rot bis Grün (Rot = kleiner Abstand, Grün = großer Abstand) und der Tastsensor wird Rot wenn er aktiviert wird. Und der ganze Roboter wird auch immer mit der Rotation, die vom Gyrosensor zurückgegeben wird, angezeigt.

### Kommandozeilen Widget
Die Kommandozeile dient vor allem zum Debuggen. In der Kommandozeile wird die Komplette Bluetooth Kommunikation angezeigt. Wie genau diese Befehle aufgebaut sind wird im Abschnitt „Kommunikation“ genauer beschrieben. Hier gibt es auch die Möglichkeit eigene Befehle zu schreiben und zu senden. Ein Kommando kann in 3 verschiedenen Farben dargestellt werden: Rot: empfangen; Grün: zum ev3 gesendet und Schwarz: selbst geschrieben.       
Um in der Kommandozeile bei sehr vielen Nachrichten noch den Überblick zu behalten haben wir 3 Filterfunktionen eingebaut. Dies können Sie in der Menüleiste unter dem Punkt „Command line“ finden. Dort kannst du entweder alle gesendeten und oder alle empfangenen Nachrichten ausblenden. Zusätzlich gibt es einen etwas feineren Filter, mit dem Sie einzelne Channels ausfiltern können. Dazu klicken sie einfach auf den Menüpunkt „Manage channel filter“  und geben sie oben links im Eingabefeld den gewünschten Channel ein. Dann können sie ihn mit „Add“ einfach hinzufügen. Um ein filter wieder zu entfernen selektieren sie ihn und klicken die „Delete“. Abschließend müssen sie den Dialog mit „Ok“ beenden und alle neuen Nachrichten mit dem angegebenen Filter werden nicht mehr angezeigt.      
Falls ihnen zu viele Nachrichten in der Kommandozeile sind können sie diese mit dem Befehl „clear“ einfach wieder leeren.

## A* Algorithmus
Dieser Artikel wird noch von Jan-Luca D. geschrieben

## Kommunikation
Um in unserem Projekt zwischen dem EV3 und dem PC kommunizieren zu können nutzen wir Bluetooth. Über Bluetooth senden wir alle Befehle an den EV3 und erhalten die jeweiligen Antworten dafür. Bei uns ist der EV3 der Server und muss daher immer gestartet damit sich der PC verbinden kann. Hat sich der PC einmal erfolgreich zum EV3 verbunden merkt er sich die MAC Adresse in der Text Datei „.mac.txt“ und versucht beim nächsten sich wieder zu dieser Adresse zu Verbinden.

### Aufbau einer Nachricht
Eine Nachricht hat immer dasselbe Format: „KANAL: WERT“. Eine Überschicht über alle Kanäle mit den jeweiligen Werten sehen sie in der folgenden Tabelle:    
       
| Kanal                    | Wert vom PC              | Wert vom EV3                     |
| :---------------------| :-------------------------| :-----------------------------|
| touchSensor  	     |                           | Wert
| distanceSensor   |                           | Wert
| infraredSensor   |                           | Wert
| ultraSensor         |                           | Wert alue
| colorSensor       | 'rgb' oder 'color'          | rgbWert or Farbname
| accel                   |                           | WertX:WertY:WertZ
| gyrol                  |                           | WertX:WertY:WertZ
| mag                    |                           | WertX:WertY:WertZ
| wall                   |                           | x:y
| path                  | 'stop' or 'turn:1\|forward:1\|...' |'Success' / 'failed' / 'error' / 'stopped'
| current             | x:y:orientierung           | x:y:orientierung           
| screen              | x:y\|x:y\|...             | Success
| motorR             | time:speed                | _ECHO_
| motorL             | time:speed                | _ECHO_
| calibrateForward | time:speedLeft:speedRight | Success
| calibrateLeft    | time:speedLeft:speedRight | Success
| calibrateRight   | time:speedLeft:speedRight | Success
| calibrateDistance| Distanz                  | Success

### EV3 und PC verbinden
Um die Verbindung zwischen den beiden Geräten herzustellen müssen beide Geräte miteinander Gekoppelt sein und auf dem EV3 die Option „visible“ in „All Network Connections“ / „Bluetooth“ aktiviert sein. Wenn das alles der Fall ist und der Server auf dem EV3 gestartet ist (Die Datei „runNavigator.sh“ in home starten) kann man die Benutzeroberfläche starten. In der Statuszeile sieht man „Connecting…“ bis der PC sich zum EV3 verbunden hat (Dies kann eine Weile dauern). Ist das Programm schon gestartet, kann man sich auch unter dem Punkt „Bluetooth“ / „Connect“ verbinden.

## Experimente
Im Verlauf unseres Projektes haben wir ein paar Experimente durchgeführt um an unser beschriebenes Ziel zu kommen. In den folgenden Abschnitten sind diese genauer erläutert. 
    
### Verbessern der Motorgenauigkeit
In diesem Experiment probieren wir zwei unterschiedliche Methoden zum Ansteuern der Motoren aus. Die beiden Möglichkeiten sind die Zeit und Geschwindigkeit von den Motoren zu setzen oder die Motoren zu einer bestimmten Tacho Position zu fahren. Bei beiden Optionen müssen die Motoren vorher Kalibriert werden um die gewünschte Distanz möglichst genau zu fahren, was wir später mit einem extra Dialog unter dem Punkt „EV3/CalibrateForward“  in der Menüleiste der Benutzeroberfläche gelöst haben. Doch in diesem Experiment muss man die Kalibrierung dem Programm übergeben.
Um herauszufinden welche Methode genauer ist, haben wir ein kleines [Testprogramm](https://github.com/jld3103/EV3-Navigator/blob/master/experiments/motorAccuracy.py) geschrieben.
#### Aufbau 
Der Aufbau dieses Experiments ist sehr einfach. Man braucht einfach nur ein 30 cm Maßband und einen EV3. Den EV3 muss man möglichst parallel zum Maßband stellen um festzustellen ob der Roboter geradeaus fährt. Je nachdem welche der beiden Methoden man testen möchte, muss man in der Zeile 46 des Programmes den richtigen Funktionsnamen einsetzen (tachoPosition oder timeAndSpeed).

#### Ausführung
Wenn alles so aufgebaut ist, wie [oben](#aufbau) beschrieben, muss man das [Testprogramm](https://github.com/jld3103/EV3-Navigator/blob/master/experiments/motorAccuracy.py) mit den Argumenten Zeit, Geschwindigkeit rechts und Geschwindigkeit links bzw. Geschwindigkeit, Tachoeinheiten rechts und Tachoeinheiten links aufrufen. Dann muss man nur noch beobachten bei welcher Variante der Roboter genauer am Ziel ankommt.

#### Ergebnis
Das Ergebnis von unserem Experiment ist, dass man mit dem setzen der Zeit und Geschwindigkeit auf bessere Ergebnisse kommt als mit dem setzen der Tachoeinheit. Hierbei handelt es sich um einen Unterschied von ca. einem cm. Also werden wir in unserem Projekt Variante eins benutzen.
      
### Die MPU9250-Daten auf dem EV3 empfangen
In diesem Experiment versuchen wir die Daten des 9-Axen Sensors auf dem EV3 zu empfangen. Wir kommunizieren nicht auf dem direkten Weg sondern über einen Arduino.
(In this experiment we try to get the  sensor data on the ev3. But between the sensor and the ev3 should be an [arduino](https://www.arduino.cc). The Arduino is a microcontroller board based on the ATmega328. We would communicate between ev3 and arduino via I2C and between arduino and sensor via SPI.     
### Construction 
You need an ev3, an arduino and a mpu9250. To connect the ev3 and the arduino there is a [howto](https://www.dexterindustries.com/howto/connecting-ev3-arduino/). You only have to connect the cable like in this [image](https://32414320wji53mwwch1u68ce-wpengine.netdna-ssl.com/wp-content/uploads/2013/02/I2C-and-Pullup-Resistors1-300x268.png). And for the SPI communication between the arduino and the ev3 you have to connect the following pins:  
        
| MPU9250   | Arduino Uno   |
| :-------- | :------------ |
| VCC       | 3.3V          |
| GND       | GND           |
| SCL       | SCK (Pin 13)  |
| SDA       | MOSI (Pin 11) |
| AD0       | MISO (Pin 12) |
| NCS       | SS (Pin 10)   |
| FSYNC     | GND           |     
     
### Execution
If everything is connected and on the arduino is running [this](https://github.com/jld3103/EV3-Navigator/blob/master/arduino/main.cpp) program, you can start the [receive](https://github.com/jld3103/EV3-Navigator/blob/master/experiments/receive.py) file in the experience folder. You have to give an argument ("A" / "G" / "M" / "T") in the commandline to start the program. This argument define which data will be read of the sensor.

### Result
The result is that you can see the the sensor data in the command line like this: "0.14:0.01:0.00". The ':' divides the three axis. )
Dieser Artikel ist noch nicht Fertig und muss noch ausführlich beschrieben werden.

## Arbeitsaufteilung      
Die Arbeitsaufteilung ist in unserem Projekt sehr flexibel und ist nur Insgesamt gesehen. Jan-Luca D. kümmert sich um den Algorithmus und Finn G. sich um die Benutzeroberfläche. Um die Kommunikation und den EV3 kümmern wir uns beide. Es kann aber trotzdem sein, dass der eine auch beim Anderem geholfen hat Fehler zu fixen.

## Aufteilung der Projektbeschreibung
In der Projektbeschreibung beschreibt Jan-Luca D. den Algorithmus und die Kommunikation un Finn beschreibt die Benutzeroberfläche und erstellt die Struktur.
