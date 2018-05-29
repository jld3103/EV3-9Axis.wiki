# Authors
Finn G. and Jan-Luca D.
***
# The first goal
is to guide the robot through the room by using a remote. The room should be divided up in 30x30 cm squares. In the beginning there is only one square. The robot explores the room and adds new squares from time to time. A square has two states: floor or wall. For driving to a specific square in the room we use the search algorithm [A*](https://en.wikipedia.org/wiki/A*_search_algorithm). Additionally you are able to control the robot with a [command line](https://github.com/jld3103/EV3-Navigator/wiki/Remote#command-line).      
To realize this we use a few expedients:
* The MPU9250 9-axis sensor to turn exactly 90°
* Bluetooth to [communicate](https://github.com/jld3103/EV3-Navigator/wiki/Communication) between remote and EV3
* PyQt4 to display the room and the command line
## Intermediate step
~~First we would test the physical possibilities of the robot in a small test area. The EV3 starter kit has an underground which is surrounded with a red line. The robot should recognize the red line as a wall. (For this we will need the color-sensor)~~  
We won't do this anymore, because this experiment can be directly ported to the distance sensor and not the color sensor, so this isn't useful.
# The second goal
is only an optional addition for fun which should show all values of the EV3 sensors in a [3D model](https://github.com/jld3103/EV3-Navigator/wiki/Remote#robot-widget). For example: The color sensor should be in the color of measured value and the orientation of the model should be the orientation of the 9-axis sensor.
***
# Taskflow
1. The user selects the destination of the EV3.
2. The A* algorithm calculates the path.
3. If the path is possible the remote sends the path to the EV3 else if shows an alert.
4. The EV3 splits the path in single commands.
5. The EV3 executes the commands one after another and informs the remote about position and orientation changes.  
   * If the EV3 detects an obstacle on the path it sends an alert to the remote.  
   * Then the remote registers the obstacle on the grid and restarts at task 2.
***
# Usage
The project could be used to
* simulate navigation in cars
* give the EV3 a better orientation in the room than just a ultrasonic or so
* give people who have no knowledge of programming (not even the EV3 Home Edition) access to a EV3
# Types
## Presentation
The program is able to display the EV3 data in 3 ways:
1. Display the [room](https://github.com/jld3103/EV3-Navigator/wiki/Remote#room-widget) as a map which the EV3 can discover with some [methods](#controlling)
2. Display the EV3 in a simple [3D model](https://github.com/jld3103/EV3-Navigator/wiki/Remote#robot-widget) with the current orientation and display actions (e.g. touch sensor press)
3. Display the data in a [command line](https://github.com/jld3103/EV3-Navigator/wiki/Remote#command-line)
***
## Controlling
1. The EV3 can be controlled over the arrow keys on your keyboard
2. The EV3 can be controlled using the search algorithm [A*](https://en.wikipedia.org/wiki/A*_search_algorithm)
## A*
A small demo can be found [here](https://jld3103.de/projects/AStar/index.html). The black dots are obstacles which are placed randomly. The blue line is the path the program chooses. The demo is written with [p5.js](https://p5js.org/).
***
# Task sharing
The current task sharing is that Jan-Luca creates the algorithm and Finn creates the GUI. But the task sharing is very flexible and we fix bugs or make some changes in both fields. You can see the author(-s) in each file.
***
# Difficulties
* Some (maybe) Ubuntu related "Segmentation fault" errors in PyQt4
* Finding the right structure matching to the given guidelines
* Lags in the 3D display method trough very detailed wheels of the EV3
* The I²C communication between the EV3 and the MPU9250-9Axis sensor. 
***
# License
The program is released under the MIT license