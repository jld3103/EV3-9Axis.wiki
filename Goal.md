# Authors
Finn G. and Jan-Luca D.
***
# The goal
is to create a program which can [communicate](https://github.com/jld3103/EV3-9Axis/wiki/Communication) with an EV3 and use a MPU9250.
* The data should be represented graphically in multiple types (e.g. 2D, 3D, "command line").
* The data could be used to orientate in a room or find a way between multiple obstacles.
* Control the EV3 only with the keyboard (e.g. arrow keys)
***
# Usage
The project could be used to
* simulate navigation in cars
* give the EV3 a better orientation in the room than just a ultrasonic or so
* give people who have no knowledge of programming (not even the EV3 Home Edition) access to a EV3
# Types
## Presentation
The program is able to display the EV3 data in 3 ways:
1. Display the [room](https://github.com/jld3103/EV3-9Axis/wiki/Remote#room-widget) as a map which the EV3 can discover with some [methods](#controlling)
2. Display the EV3 in a simple [3D model](https://github.com/jld3103/EV3-9Axis/wiki/Remote#robot-widget) with the current orientation and display actions (e.g. touch sensor press)
3. Display the data in a [command line](https://github.com/jld3103/EV3-9Axis/wiki/Remote#message-line-edit-widget)
***
## Controlling
1. The EV3 can be controlled over the arrow keys on your keyboard
2. The EV3 can be controlled using the search algorithm [A*](https://en.wikipedia.org/wiki/A*_search_algorithm)
## A*
A small demo can be found [here](https://jld3103.de/projects/AStar/index.html). The black dots are obstacles which are placed randomly. The blue line is the path the program chose.
***
# Difficulties
* Some (maybe) Ubuntu related "Segmentation fault" errors in PyQt4
* Finding the right structure matching to the given guidelines
* Lags in the 3D display method trough very detailed wheels of the EV3
* The I²C communication between the EV3 and the MPU9250-9Axis sensor. 
***
# License
The program is released under the MIT license