3D Graphic of the robot

## PyQt4 for the design
For the design of the 3D robot we use [PyQt4](https://wiki.python.org/moin/PyQt). PyQt is one of the two most popular Python bindings for the Qt cross-platform GUI/XML/SQL C++ framework. 
<br>
<br>
There are three widgets in the window. The room widget, the robot widget and the message line edit widget.
<br>
### Robot widget
The robot widget displays the EV3 in a 3D graphic. We use PyOpenGL and PyQt to display the 3D graphic. The robot ist split in seperate objects which are described in [obj](https://de.wikipedia.org/wiki/Wavefront_OBJ) files. For the lightning we calculate the normals of the faces.
<br>
### Room widget
The room widget displays the whole room with all detected barriers.
<br>
### Message line edit widget
The message line edit widget is a small command line for the bluetooth communication to the EV3. The input has to be in the correct format. This format is described in [communication](https://github.com/jld3103/EV3-9Axis/wiki/Communication).

_TODO:_
* Show all barriers in one room