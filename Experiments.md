Here you can see all our experiments and tests needed to reach our goal.     
    
## Improve the accuracy of the robot
In this experiment we try diffrent methods to imporve the accuracy. There are a two possibilities to control the motors. You can set time and speed of the motor or you can run the motor to an absolute tacho position. In both variants we need to calibrate the motors before we start, because each motor is a bit diffrent. This problem we solved with a calibrate dialog in the GUI (Menubar -> EV3/CalibrateForward).    
To try out which variant is more accurate we wrote a small [code](https://github.com/jld3103/EV3-Navigator/blob/master/experiments/motorAccuracy.py) in the experiments folder. In this small example the calibration is hard-coded.  
### Construction    
The construction is very simple. You only need a 30 cm tape measure and the ev3.

### Execution
You put the ev3 to the start of the tape measure and start the programm. You can try both methods and look which one is better.

### Result
Setting time and speed is more accurate at higher speeds than driving to an absolute position. In the first variant there is a deviation  of about 0.5 cm and the other method has a deviation of about 1 cm. So the result is that the first method is better and we will use this in our project.
      
## Get the mpu9250 data on the ev3
In this experiment we try to get the sensor data on the ev3. But between the sensor and the ev3 should be an [arduino](https://www.arduino.cc). The Arduino is a microcontroller board based on the ATmega328. We would communicate between ev3 and arduino via I2C and between arduino and sensor via SPI.     
### Construction 
You need an ev3, an arduino and a mpu9250. To connect the ev3 and the arduino there is a [howto](https://www.dexterindustries.com/howto/connecting-ev3-arduino/). You only have to connect the cable like in this [image](https://32414320wji53mwwch1u68ce-wpengine.netdna-ssl.com/wp-content/uploads/2013/02/I2C-and-Pullup-Resistors1-300x268.png). And for the SPI communication between the arduino and the ev3 you have to connect the following pins:  
        
| MPU9250   | Arduino Uno   |
| :-------- | :------------ |
| VCC       | 3.3V          |
| GND       | GND           |
| SCL       | SCK (Pin 13)  |
| SDA       | MOSI (Pin 11) |
| AD0       | MISO (Pin 12) |
| NCS       | SS (Pin 10)   |
| FSYNC     | GND           |     
     
### Execution
If everything is connected and on the arduino is running [this](https://github.com/jld3103/EV3-Navigator/blob/master/arduino/main.cpp) programm, you can start the [receive](https://github.com/jld3103/EV3-Navigator/blob/master/experiments/receive.py) file in the experience folder. You have to give an argument ("A" / "G" / "M" / "T") in the commandline to start the programm. This argument define which data will be read of the sensor.

### Result
The result is that you can see the the sensor data in the command line like this: "0.14:0.01:0.00". The ':' divides the three axis.