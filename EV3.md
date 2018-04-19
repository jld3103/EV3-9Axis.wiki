The EV3 answers questions and execute commands from the remote.    

## MPU9250 9-Axis sensor
The MPU9250 is a 9-axis sensor with a gyroscope, an accelerometer and a magnometer. For reading the data of the sensor we use the [FaBo9AXIS-MPU9250-Python](https://github.com/FaBoPlatform/FaBo9AXIS-MPU9250-Python) library. The communication between the 9-axis sensor and the EV3 is via I²C. For more details about the senor you can read the [datasheet](https://www.invensense.com/wp-content/uploads/2015/02/PS-MPU-9250A-01-v1.1.pdf).

_TODO:_
* Test the [FaBo9AXIS-MPU9250-Python](https://github.com/FaBoPlatform/FaBo9AXIS-MPU9250-Python) library
* Add functions for calculating the speed and the exact orientation in degrees
* Analyze the room with a ultra sonic and a compass and show it in the graphics