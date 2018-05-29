The EV3 answers questions and executes commands from the remote.    

# MPU9250 9-Axis sensor
The [MPU9250](https://www.invensense.com/wp-content/uploads/2015/02/PS-MPU-9250A-01-v1.1.pdf) is a 9-axis sensor with a 3-axis gyroscope, a 3-axis accelerometer and a 3-axis magnometer. Between the sensor and the ev3 should be an arduino. The Arduino is a microcontroller board based on the ATmega328. For reading the data of the sensor we use the [MPU9250-library](https://github.com/bolderflight/MPU9250) on the arduino. The communication between the 9-axis sensor and the Arduino is via [SPI](https://de.wikipedia.org/wiki/SPI) and the communication between the Arduino and EV3 is via [I2C](https://de.wikipedia.org/wiki/I%C2%B2C).    
   
We use the [Accelerometer](#accelerometer) for calculating the speed of the robot and the magnometer and gyroscope for calculating the rotation of the robot (rotate exact 90°).

## Connecting the sensor
You will need an arduino and a MPU9250. To connect the ev3 and the arduino there is a [howto](https://www.dexterindustries.com/howto/connecting-ev3-arduino/). You only have to connect the cable like in this [image](https://32414320wji53mwwch1u68ce-wpengine.netdna-ssl.com/wp-content/uploads/2013/02/I2C-and-Pullup-Resistors1-300x268.png). And for the SPI communication between the arduino and the ev3 you have to connect the following pins:  
        
| MPU9250   | Arduino Uno   |
| :-------- | :------------ |
| VCC       | 3.3V          |
| GND       | GND           |
| SCL       | SCK (Pin 13)  |
| SDA       | MOSI (Pin 11) |
| AD0       | MISO (Pin 12) |
| NCS       | SS (Pin 10)   |
| FSYNC     | GND           |     
     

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