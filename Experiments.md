Here you can see all our experiments and tests needed to reach our goal.     
    
## Improve the accuracy of the robot
In this experiment we try diffrent methods to imporve the accuracy. There are a two possibilities to control the motors. You can set time and speed of the motor or you can run the motor to an absolute tacho position. In both variants we need to calibrate the motors before we start, because each motor is a bit diffrent. This problem we solved with a calibrate dialog in the GUI (Menubar -> EV3/CalibrateForward).    
To try out wich variant is more accurate we wrote a small [code](https://github.com/jld3103/EV3-Navigator/blob/master/experiments/motorAccuracy.py) in the experiments folder. In this small example the calibration is hard-coded.  
### Construction    
The construction is very simple. You only need a 30 cm tape measure and the ev3.

### Execution
You put the ev3 to the start of the tape measure and start the programm. You can try both methods and look which one is better.

### Result
The result of this experimence we will see in the next days.