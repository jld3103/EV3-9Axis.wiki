This is the communication between the EV3 and a computer via bluetooth
<br>
<br>
_Successes:_
* Create connection between one device and another over bluetooth

_Message:_
<br>
A message is desribed by the class Message and has a channel, a name and a level. <br>
The structure of a message is "Channel: name (level)". <br>
All channels with the correct value format for questions (always from the Computer):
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