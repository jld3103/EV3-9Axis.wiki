
# PyQt4 for the design
For the GUI we use [PyQt4](https://wiki.python.org/moin/PyQt). PyQt is one of the two most popular Python bindings for the Qt cross-platform GUI/XML/SQL C++ framework.      

![GUI](https://user-images.githubusercontent.com/37025527/38853037-4e2696a2-421c-11e8-9b16-eda47f429860.jpg)   
There are three widgets in the window. The [room](#room-widget) widget (left), the [robot](#robot-widget) widget (top right) and the [command line](#command-line) widget (bottom left).    
## Room widget
Any size of the room is possible, but larger is obviously slower and the physics will be a problem in a large room. The EV3 moves in a grid where both sides of every square side have the size of the longest side of the EV3. The MPU9250 is used to check if the EV3 really has turned 90 degrees and to check if the EV3 moves. (e.g. The acceleration should change if he drives against a wall.)
If the EV3 detects a wall which he detects normaly with the distance sensor he knows that there is a wall and informs the GUI. So the blank image on the GUI turns by and by to a image of the room.
There are some more ways to find out a wall. If the wall is too low for the distance Sensor, the touch Sensor will be touched. And if the acceleration of the MPU9250 says there is no moving, than the EV3 notices the wall, too.  
          
For driving to a specific square in the room we use the search algorithm A*. This algorithm considers all known walls in the room. You should be able to click on any point in the room. After calculating the route, the shortest way to the point will be shown in the color blue. Than the remote sends all commands (forward, left, right, ...) to the EV3. The EV3 will try the way. When he detects a wall, he stops and informs the GUI which will calculate the new route. This process is carried out until the robot has arrived the clicked square (if possible).
## Robot widget
The robot widget displays the EV3 in a 3D graphic. In this graphic all values ​​of the sensors are displayed. For example, the color sensor will be in the color of the underground. The orientation of the 9-axis sensor is also displayed. We use PyOpenGL and PyQt4 to display the 3D graphic. The robot is split in separate objects which are described in [obj](https://de.wikipedia.org/wiki/Wavefront_OBJ) files. For the lightning we calculate the normals of the faces. 
## Command line
The command line widget is a small command line for the bluetooth communication to the EV3. The input has to be in the correct format. This format is described in [communication](https://github.com/jld3103/EV3-Navigator/wiki/Communication#message). This widget is a specific QTextEdit. The command line is for controling the bluetooth communication. Normaly you don't need it, but for testing it is very useful.

_TODO:_
* Close the window when ctrl+c is pressed in the console ([Maybe this is a solution](https://www.mail-archive.com/pyqt@riverbankcomputing.com/msg13758.html))