This is the communication between the EV3 and a computer via bluetooth      
      
## Structure
The EV3 is the server of the bluetooth communication and the remote is the client.
The bluetooth communication is in another thread which has the options to connect, disconnect, send messages and listen for messages. On the remote, the mac address of the connected device is saved in a text file to reconnecting to the same device the next time. If this process fails, the remote search for all available bluetooth devices.     
To communicate between remote and ev3 we use the [Message](#message) class.

## Message
A message is desribed by the class Message and has a [channel](#channels) and a name.      
The structure of a message is "Channel: value".   

## Channels  
The channels aren't final and can be change every time, but this is the overview of the current channels. Not all channels will be use later in the program. But you can use these channels in the command line for more information about the sensors. If you would have all updates of a specific sensor, than you can send 'CHANNEL: update'.     
      
All channels for questions (always from the Remote):   

| Channel | Remote value | EV3 value|
| :------| :-----------| :-----------|
| calibrateForward | time:speedLeft:speedRight | success
| calibrateLeft| time:speedLeft:speedRight | success
| calibrateRight| time:speedLeft:speedRight | success
| calibrateLeft| time:speedLeft:speedRight | success
| calibrateLeft| time:speedLeft:speedRight | success
| calibrateLeft| time:speedLeft:speedRight | success
| calibrateLeft| time:speedLeft:speedRight | success
| calibrateLeft| time:speedLeft:speedRight | success
| calibrateLeft| time:speedLeft:speedRight | success
| calibrateLeft| time:speedLeft:speedRight | success     

* "calibrateForward: time:speedLeft:speedRight"
* "calibrateLeft: time:speedLeft:speedRight"
* "calibrateRight: time:speedLeft:speedRight"
* "path: turn:1|forward:1|..."
* "current: x:y"
* "touchSensor: "
* "distanceSensor: " (Returns the infrared value or the ultra value)
* "infraredSensor: "
* "ultraSensor: "
* "colorSensor: rgb" / "colorSensor: color"
* "screen: x|y:x|y:..."
* "motorR: time:speed"
* "motorL: time:speed"
* "accel: x:y:z"
* "gyrol: x:y:z"
* "mag: x:y:z"

And all channels for the answers (always from EV3):
* "move: nextSquare/turnRight/turnLeft"
* "touchSensor: value"
* "distanceSensor: value"
* "ultraSensor: value"
* "infraredSensor: value"
* "colorSensor: valueR:valueG:valueB" / "colorSensor: colorName"
* "screen: receivedValue"
* "motorR: time:speed"
* "motorL: time:speed"
* "accel: valueX:valueY:valueZ"
* "gyrol: valueX:valueY:valueZ"
* "mag: valueX:valueY:valueZ"
* "calibrateForward: success"
* "calibrateLeft: success"
* "calibrateRight: success"

_TODO:_