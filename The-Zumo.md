The Zumo is the robot that drives around using a users inputted commands. 

It has two main elements. The motors that make it drive and the reflectance sensor that keeps it inbounds on a track.

## Zumo Motors

There is a ZumoMotors library that is used for this. 

In this project a global variable called motors is used. All that is needed to get the motors running is calling the setLeftSpeed and setRightSpeed functions on the motors variable and inputting an integer as a parameter that is the speed you want the motors to go.

## Reflectance sensor

There is a ZumoReflectanceSensorArray library that is used for this

In this project a global variable called reflectanceSensors is used. The sensors are calibrated by calling calibrate on the reflectanceSensors variable. This allows the Zumo to be able to tell when it is going over a black line on a track.

The sensor values at all times are stored in a variable called sensorValues which is an array holding the value of all 6 of the sensors on the Zumo. These values are constantly checked in the Arduino loop and if any go over a black line then the Zumo will reposition itself to stay away from it.