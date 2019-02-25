## Robot Safety Light

## Code up limit switch for grabber
See http://wpilib.screenstepslive.com/s/currentCS/m/java/l/599709-switches-using-limit-switches-to-control-behavior for information on how to do this. Digitial IO port for this is 4.
Sample code for reading limit switch input
```
DigitalInput dIn = new DigitalInput(Mappings.grabberLimitSwitch);
if (dIn.get())
	// Switch High
else
	// Switch Low
```

## Extend SharpIR distance sensor for left/right
There is an IR sensor on the left and right bumper. Update code to support 2 sensors, and be able to ask for left or right sensor.
### Done/Untested

## Make 2 instances of HCSR04 class for left/right
There is one of these sensors on each side. Make 2 instances, and be able to ask for left or right sensor.
### Done/Untested

## Check Digital and Analog input assignments!

	// DIO 0-3 are HCSR04 ultrasonic distance sensors
	// Analog 0 and 1 are left and right IR distance sensors


