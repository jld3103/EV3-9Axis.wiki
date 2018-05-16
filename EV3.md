The EV3 answers questions and executes commands from the remote.    

# MPU9250 9-Axis sensor
The MPU9250 is a 9-axis sensor with a 3-axis gyroscope, a 3-axis accelerometer and a 3-axis magnometer. For reading the data of the sensor we use the [MPU9250](https://github.com/bolderflight/MPU9250) library on the arduino. The communication between the 9-axis sensor and the Arduino is via [SPI](https://de.wikipedia.org/wiki/SPI) and the communication between the Arduino and EV3 is via [I2C](https://de.wikipedia.org/wiki/I%C2%B2C). For more details about the senor you can read the [datasheet](https://www.invensense.com/wp-content/uploads/2015/02/PS-MPU-9250A-01-v1.1.pdf).   
   
We use the [Accelerometer](#accelerometer) for calculating the speed of the robot and the magnometer and gyroscope for calculating the rotation of the robot (rotate exact 90°).

## Accelerometer
The acceleromter returns the data in [metre per second squared](https://en.wikipedia.org/wiki/Metre_per_second_squared).
From the acceleration you can calculate the traveled distance using this formula:
s: Distance in m
t: Time in seconds
a: Acceleration in m/(s^2)
s = 0,5 * a(t) * (t^2)

Examples:
* t =  1  
  a = 0.5  
  => s = 0,5 * 0.5 * (1^2)  
  => s = 0.25
* t = 10  
  a = 2  
  => s = 0,5 * 2 * (10^2)  
  => s = 100

## Magnometer/Gyroscope
We use the combination of this two sensors to get the exactly rotation of the robot.

_TODO:_
* Add functions for calculating the speed and the exact orientation in degrees