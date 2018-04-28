This is the communication between the EV3 and a computer via bluetooth      
      
## Structure
The EV3 is the server of the bluetooth communication and the remote is the client.
The bluetooth communication is in another thread which has the options to connect, disconnect, send [messages](#message) and listen for [messages](#message). On the remote, the mac address of the connected device is saved in text file for reconnecting the next time to the same device. If this process fails, the remote search for all available bluetooth devices.     
A communication has always the same structure. It's starts from the remote with one of the [channels](#channels). Then the EV3 answeres with the same channel and the correct value.

## Message
A message is desribed by the class Message and has a channel and a name.      
The structure of a message is "Channel: name".   

## Channels  
The channels aren't final and can be change every time, but this is the overview of the current channels. Not all channels will be use later in the program. But you can use this channels in the command line for more information about the sensors.     
      
All channels for questions (always from the Computer):      
* "touchSensor: "
* "infraredSensor: "
* "colorSensor: rgb" / "colorSensor: color"
* "screen: x|y:x|y:..."
* "motorR: time:speed"
* "motorL: time:speed"
* "accel: x:y:z"
* "gyrol: x:y:z"
* "mag: x:y:z"

And all channels for the anwers (always from EV3):
* "touchSensor: value"
* "infraredSensor: value"
* "colorSensor: valueR:valueG:valueB" / "colorSensor: colorName"
* "screen: receivedValue"
* "motorR: time:speed"
* "motorL: time:speed"
* "accel: valueX:valueY:valueZ"
* "gyrol: valueX:valueY:valueZ"
* "mag: valueX:valueY:valueZ"

_TODO:_