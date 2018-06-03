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
      
All current channels:       
       
| Channel          | Remote value              | EV3 value                     |
| :----------------| :-------------------------| :-----------------------------|
| touchSensor      |                           | value
| distanceSensor   |                           | value
| infraredSensor   |                           | value
| ultraSensor      |                           | value
| colorSensor      | 'rgb' or 'color'          | rgbValue or colorName
| accel            |                           | valueX:valueY:valueZ
| gyrol            |                           | valueX:valueY:valueZ
| mag              |                           | valueX:valueY:valueZ
| wall             |                           | x:y
| path             | 'stop' or 'turn:1\|forward:1\|...' |'Success' / 'failed' / 'error' / 'stopped'
| current          | x:y:orientation           | x:y:orientation
| screen           | x:y\|x:y\|...             | Success
| motorR           | time:speed                | _ECHO_
| motorL           | time:speed                | _ECHO_
| calibrateForward | time:speedLeft:speedRight | Success
| calibrateLeft    | time:speedLeft:speedRight | Success
| calibrateRight   | time:speedLeft:speedRight | Success
| calibrateDistance| distance                  | Success